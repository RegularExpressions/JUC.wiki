# JUC线程池 ThreadPoolExecutor源码解析

## 成员
### 线程池状态ctl
ctl变量把int型的bit分为了两部分：
* 高3bit位表示线程池的状态
  1. 0b111 -> RUNNING
  2. 0b000 -> SHUTDOWN
  3. 0b001 -> STOP
  4. 0b010 -> TIDYING
  5. 0b011 -> TERMINATED
* 低29bit位表示线程池所有的线程数量
```java
    private final AtomicInteger ctl = new AtomicInteger(ctlOf(RUNNING, 0)); //0b111 0000 ... 0000(29个0)
    private static final int COUNT_BITS = Integer.SIZE - 3;  //32 -3 = 29
    private static final int CAPACITY   = (1 << COUNT_BITS) - 1;  //0001 1111 ... 1111 (29个1)

    // runState is stored in the high-order bits
    private static final int RUNNING    = -1 << COUNT_BITS;  //0b111 0000 ... 0000(29个0)
    private static final int SHUTDOWN   =  0 << COUNT_BITS;  //0b000 0000 ... 0000(29个0)
    private static final int STOP       =  1 << COUNT_BITS;  //0b001 0000 ... 0000(29个0)
    private static final int TIDYING    =  2 << COUNT_BITS;  //0b010 0000 ... 0000(29个0)
    private static final int TERMINATED =  3 << COUNT_BITS;  //0b011 0000 ... 0000(29个0)

    private static int ctlOf(int rs, int wc) { return rs | wc; }
```
线程池状态的流转如下
![image](https://user-images.githubusercontent.com/26507020/231445601-2839e9e2-7122-4a4d-a8bc-33f966a36f27.png)

## 构造器
```java
/**
 * @param corePoolSize    核心线程数
 * @param maximumPoolSize 最大线程数
 * @param keepAliveTime   空闲线程等待超时时间
 * @param unit            超时时间单位
 * @param workQueue       阻塞任务队列
 * @param threadFactory   线程工厂
 * @param handler         拒绝策略
 */
  public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              ThreadFactory threadFactory,
                              RejectedExecutionHandler handler) {
        //非法参数的检测
        if (corePoolSize < 0 ||
            maximumPoolSize <= 0 ||
            maximumPoolSize < corePoolSize ||
            keepAliveTime < 0)
            throw new IllegalArgumentException();
        //空指针检测
        if (workQueue == null || threadFactory == null || handler == null)
            throw new NullPointerException();

        this.acc = System.getSecurityManager() == null ?
                null :
                AccessController.getContext();
        //分别给 核心线程数，最大线程数， 空闲线程等待超时时间，阻塞任务队列，线程工厂，拒绝策略 成员属性赋值
        this.corePoolSize = corePoolSize;
        this.maximumPoolSize = maximumPoolSize;
        this.workQueue = workQueue;
        this.keepAliveTime = unit.toNanos(keepAliveTime);
        this.threadFactory = threadFactory;
        this.handler = handler;
    }
```
## execute 方法解析
持有线程池对象的方法调用execute，传入待执行的task，线程池负责异步地执行这个task
```java
  public void execute(Runnable command) {
        //判空校验
        if (command == null)
            throw new NullPointerException();
        //获取ctl的值，高3bit位代表线程池状态，低29bit位表示线程池所有的线程数量
        int c = ctl.get();

        //workerCountOf(c)获取c的低29位值，低29bit位表示线程池所有的线程数量
        //该if分支判断线程池所有线程数量是否小于核心线程数
        if (workerCountOf(c) < corePoolSize) {
            //线程池线程数量小于核心线程数,则添加核心线程，并将此次提交的command交给新添加的核心线程处理
            if (addWorker(command, true))
                return; //如果起新线程成功了，直接返回
            //执行到这里，说明情况发生了变化。
            c = ctl.get(); 
        }
        //执行到次if分支，说明线程池线程数已经大于 核心线程数
        if (isRunning(c) && workQueue.offer(command)) { //如果线程池状态依然在运行中 && command进入阻塞队列成功（有界队列未满）
            //执行到这，说明command已入队 且线程池状态为 在运行中
            int recheck = ctl.get();
            //二次检查
            if (!isRunning(recheck) && remove(command)) //如果此时线程池状态 变更了（变为了非运行状态），且成功将新添加的已入队的command移出队列
                reject(command); //执行拒绝策略
            //执行到此if分支，（线程池状态为运行 || 线程池状态为非运行但将command移出队列失败）
            else if (workerCountOf(recheck) == 0)  //线程池的线程数为0（核心线程数允许为0，最大线程数最小为1，这种情况是存在的） 
                //因为核心线程数允许为0，有可能刚入队，池里唯一的线程就死掉了
                addWorker(null, false); //补充一个非核心线程，保证线程池最少有一个非核心线程存在
        }
        //执行到次if分支，说明（线程池状态为非运行 || 线程池状态为运行但command进入阻塞队列失败，说明队列已满）
        else if (!addWorker(command, false)) // 尝试添加非核心线程去处理
            reject(command); //执行拒绝策略
    }

 private static int workerCountOf(int c)  { return c & CAPACITY; } //获取c的低29位值

 private static final int CAPACITY   = (1 << COUNT_BITS) - 1;  //0001 1111 ... 1111 (29个1)

 //状态为RUNNING，只有 RUNNING 比 SHUTDOWN 小     
 private static boolean isRunning(int c) {
        return c < SHUTDOWN;
 }
```
execute方法体现了线程池执行任务的策略：

* 如果线程数量小于corePoolSize，那么不入队，尝试创建新的核心线程来执行此时传入的task，直到线程池数量大于等于核心线程数。
* 如果线程数量大于等于了corePoolSize，那么只要队列未满，就将task入队，核心线程类似于消费者，空闲的核心线程就会去队列取任务去执行。
* 如果线程数量大于等于了corePoolSize，且队列已满。说明任务太多，核心线程消费不过来了，那么以最大线程数maximumPoolSize作为限制，再创建一个新的非核心线程去执行此时传入的task，创建的非核心线程在执行完第一次传入的task后，同核心线程一样，空闲的非核心线程类似于消费者会去队列取任务去执行。
* 如果线程数量等于了maximumPoolSize，且队列已满。说明核心线程+非核心线程加起来都处理不过来了，那么将执行拒绝策略。

## addWorker方法解析
```java
/**
   尝试创建一个工作线程去处理任务

 * @param firstTask  execute传入的任务，可为空
 * @param core 是否核心线程的标识， addWorker根据此标识判断 用corePoolSize还是maximumPoolSize 来限定线程池线程数
 */
 private boolean addWorker(Runnable firstTask, boolean core) {
        retry:
        for (;;) {
            int c = ctl.get();
            //根据ctl，只留下ctl的高3位（eg：0b001 0000 ... 0000），
            //这样就方便与事先定义好的SHUTDOWN（0b000 0000 ... 0000）等状态比较了
            int rs = runStateOf(c); 

            // 
            if (rs >= SHUTDOWN &&
                ! (rs == SHUTDOWN &&
                   firstTask == null &&
                   ! workQueue.isEmpty()))
                return false;

            for (;;) {
                int wc = workerCountOf(c);
                if (wc >= CAPACITY ||
                    wc >= (core ? corePoolSize : maximumPoolSize))
                    return false;
                if (compareAndIncrementWorkerCount(c))
                    break retry;
                c = ctl.get();  // Re-read ctl
                if (runStateOf(c) != rs)
                    continue retry;
                // else CAS failed due to workerCount change; retry inner loop
            }
        }

        boolean workerStarted = false;
        boolean workerAdded = false;
        Worker w = null;
        try {
            w = new Worker(firstTask);
            final Thread t = w.thread;
            if (t != null) {
                final ReentrantLock mainLock = this.mainLock;
                mainLock.lock();
                try {
                    // Recheck while holding lock.
                    // Back out on ThreadFactory failure or if
                    // shut down before lock acquired.
                    int rs = runStateOf(ctl.get());

                    if (rs < SHUTDOWN ||
                        (rs == SHUTDOWN && firstTask == null)) {
                        if (t.isAlive()) // precheck that t is startable
                            throw new IllegalThreadStateException();
                        workers.add(w);
                        int s = workers.size();
                        if (s > largestPoolSize)
                            largestPoolSize = s;
                        workerAdded = true;
                    }
                } finally {
                    mainLock.unlock();
                }
                if (workerAdded) {
                    t.start();
                    workerStarted = true;
                }
            }
        } finally {
            if (! workerStarted)
                addWorkerFailed(w);
        }
        return workerStarted;
    }

 //将c 的低29位全部置为0，相当于只留下c的高3位
 private static int runStateOf(int c)  { return c & ~CAPACITY; }  // c & ~ 0001 1111 ... 1111 -> c & 1110 0000 ... 0000
```
