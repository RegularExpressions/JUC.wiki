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
以上线程池的状态值是有序的，从小到大是 RUNNING < SHUTDOWN < STOP < TIDYING < TERMINATED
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

 private final HashSet<Worker> workers = new HashSet<Worker>();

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

            //在创建线程前，先对线程池状态进行检查，针对下列情况就不用创建线程了
            //1.线程池状态是STOP及以下(TIDYING,TERMINATED),这些状态不需要处理task了，也就不需要创建新线程了
            //2.线程池状态是SHUTDOWN，firstTask不为空，SHUTDOWN状态不能再接受新的task，不需要创建新线程
            //4.线程池状态是SHUTDOWN，firstTask为空，但阻塞队列为空，意味着不需要创建新线程，因为没有待执行的任务了
            if (rs >= SHUTDOWN &&
                ! (rs == SHUTDOWN &&
                   firstTask == null &&
                   ! workQueue.isEmpty()))
                return false;

            // 过了上面的if分支校验，只有下列两种情况
            // 1.线程池状态是RUNNING，表示线程池依然在运行中
            // 2.线程池状态是SHUTDOWN，firstTask为空（代表没有新添加的任务），阻塞队列不为空
            //情况2 需要去创建新的线程去处理阻塞队列中剩余的任务

           //对线程池持有线程数进行判断 
           //&& cas ctl的值，因为ctl低29位表示线程池线程数量，在创建新线程前将ctl低29位+1
            for (;;) {     
                int wc = workerCountOf(c); //获取到线程池持有的线程数

                //限定线程池持有的线程数不能大于最大值
                // or 根据core的参数判断，core为true，表示此次创建的是核心线程，则限定线程池持有的线程数不能大于等于核心线程数
                // core为false，表示此次创建的是非核心线程，则限定线程池持有的线程数不能大于等于最大线程数
                if (wc >= CAPACITY ||
                    wc >= (core ? corePoolSize : maximumPoolSize))
                    return false; //上述条件不满足，则不创建新的线程
                
                //cas 将（ctl）线程池持有线程数+1
                //cas 失败有如下可能：
                // 注：因为ctl 高3位表示线程池状态。低29位表示线程数量，二者任意一个变化都会导致cas失败
                // 1.线程池状态变了
                // 2.线程池持有的数量变化了
                if (compareAndIncrementWorkerCount(c))
                    break retry; //如果cas 成功，说明ctl已经成功给线程数量+1，跳出外层循环

                //执行到次，说明cas 失败了，则重新取出ctl，再对线程池状态进行判断，判断其是否变化
                //如果线程池状态变化的话，继续执行外层循环，做状态校验等
   //如果是线程池数量变化的话，可能是别的线程调用导致线程池数量变化了，此时会继续内层循环，循环cas，直到ctl成功+1
                c = ctl.get();  // Re-read ctl
                if (runStateOf(c) != rs)
                    continue retry;
                // else CAS failed due to workerCount change; retry inner loop
            }
        }

        //执行到这，说明通过了线程池的状态校验 && 通过了线程数量校验 && ctl线程数量成功+1
        //后面的逻辑就开始创建工作线程了
        boolean workerStarted = false;
        boolean workerAdded = false;
        Worker w = null;
        try {
           //创建工作线程，new Work的详细逻辑 看 **Worker的构造函数**
            w = new Worker(firstTask);
            //取出new Worker时创建的线程对象
            final Thread t = w.thread;
            if (t != null) {
                final ReentrantLock mainLock = this.mainLock;
                //上锁，保证后续代码的线程安全
                mainLock.lock();
                try {
                    // Recheck while holding lock.
                    // Back out on ThreadFactory failure or if
                    // shut down before lock acquired.
                    //上锁成功后重新获取ctl的线程池状态，做二次检查
                    int rs = runStateOf(ctl.get());
                    
                    // 1.线程池状态是RUNNING，表示线程池依然在运行中
                    // 2.线程池状态是SHUTDOWN，firstTask为空（代表没有新添加的任务）
                    if (rs < SHUTDOWN ||
                        (rs == SHUTDOWN && firstTask == null)) {
                        if (t.isAlive()) // precheck that t is startable
                            throw new IllegalThreadStateException();
                        //将创建的work对象添加到线程池成员workers（HashSet<Worker>）进行后续管理
                        workers.add(w);
                      //largestPoolSize 记录当前线程池最多的时候持有的线程数
                        int s = workers.size();
                        if (s > largestPoolSize)
                            largestPoolSize = s;
                        workerAdded = true;
                    }
                } finally {
                    //解锁
                    mainLock.unlock();
                }
                //如果work对象添加到线程池成员workers成功了，则启动此线程
                if (workerAdded) {
                   //start后执行的就是work对象的run方法
                    t.start();
                    workerStarted = true;
                }
            }
        } finally {
            if (! workerStarted)
            //进入此if分支，此时线程池状态不是RUNNING了，是SHUTDOWN及以下
               addWorkerFailed(w);
        }
        return workerStarted;
    }

 // Worker对象，是线程池的一个内部类，继承了Runnable，所以可作Runnable传入Thread
 // 继承了AQS，自带同步Lock
 private final class Worker
        extends AbstractQueuedSynchronizer
        implements Runnable{
/**
   Worker的构造函数
 * @param firstTask  execute传入的任务
 */
   Worker(Runnable firstTask) {
            setState(-1); // inhibit interrupts until runWorker
            this.firstTask = firstTask;
            //通过线程池的threadFactory创建线程，并将当前work对象作Runnable传入
            //这样后续线程start后执行的就是work对象的run方法
            this.thread = getThreadFactory().newThread(this);
   }
}

 private final ReentrantLock mainLock = new ReentrantLock();

 private static final int CAPACITY   = (1 << COUNT_BITS) - 1; //0001 1111 ... 1111 (29个1)

 //将c 的低29位全部置为0，相当于只留下c的高3位
 private static int runStateOf(int c)  { return c & ~CAPACITY; }  // c & ~ 0001 1111 ... 1111 -> c & 1110 0000 ... 0000

 //将c 的高3位置为0，留下c 的低29位，相当于获取线程池持有的线程数
 private static int workerCountOf(int c)  { return c & CAPACITY; }
```
addWorker方法的逻辑流程大致如下：
* 想要创建新线程，就必须将ctl的线程数量部分加1
  * 但这还有个大前提，那就是线程池状态必须符合下面两种情况，才需要创建新线程。
  * 1.状态为RUNNING
  * 2.状态为SHUTDOWN，且task阻塞队列非空，这种情况需要新起线程来执行剩余task。当然，firstTask参数必须null，因为此时不允许处理新task了。并且如果firstTask参数为null，那么新创建线程将会从task队列中取出任务来执行，这就达到了新创建线程来执行剩余task 的目的
* ctl的线程数量部分成功加1后，就需要创建新线程，并启动线程
  * 利用线程工厂创建Worker，Worker里包含了新线程
  * 检测线程池状态没有发生变化后（符合上面两种情况），将Worker加入集合，启动新线程
  * 检测线程池状态发生变化后，那新线程不能被启动，则需要把已创建的Worker从集合中移除，并且把ctl的线程数量部分再减1（addWorkerFailed便是处理这部分逻辑）

综上所述，此函数返回true就代表新线程创建并成功启动了；返回false，就是因为当前线程池状态不对or线程池数量够了而没有创建启动新线程 

## addWorkerFailed方法解析
addWorkerFailed方法核心逻辑是 把已创建的Worker从集合中移除，并且把ctl的线程数量部分再减1
```java 
 private void addWorkerFailed(Worker w) {
        final ReentrantLock mainLock = this.mainLock;
        //上锁
        mainLock.lock();
        try {
            ////如果集合存在，移除它
            if (w != null)
                workers.remove(w);
            //循环cas，直到成功把ctl的线程数量-1
            decrementWorkerCount();
            //尝试将线程池状态置为终结（TERMINATED）
            tryTerminate();
        } finally {
            mainLock.unlock();
        }
    }

    private void decrementWorkerCount() {
        do {} while (! compareAndDecrementWorkerCount(ctl.get()));
    }

    private boolean compareAndDecrementWorkerCount(int expect) {
        return ctl.compareAndSet(expect, expect - 1);
    }

    final void tryTerminate() {
        for (;;) {
            int c = ctl.get();
            //如果线程池状态是运行中（RUNNING）
            //or 线程池状态是TIDYING及以下（已经是TIDYING，那么不需要当前线程去帮忙了） **情况二**
            //or 线程池状态是 SHUTDOWN且阻塞队列不为空
            //则不需要当前线程将线程池终结
            if (isRunning(c) ||
                runStateAtLeast(c, TIDYING) ||
                (runStateOf(c) == SHUTDOWN && ! workQueue.isEmpty()))
                return;

            //如果线程池中还存在未终结的线程
            if (workerCountOf(c) != 0) { // Eligible to terminate
                //中断一个空闲线程，中断状态会自己传播
                **interruptIdleWorkers**(ONLY_ONE);
                return;
            }

            final ReentrantLock mainLock = this.mainLock;
            mainLock.lock();
            try {
                // 将线程池状态循环cas 置为TIDYING
                if (ctl.compareAndSet(c, ctlOf(TIDYING, 0))) {
                    try {
                        terminated(); //空实现
                    } finally {
                        //当前线程将线程池状态变成了TIDYING，当前线程就负责转为TERMINATED（这解释了 **情况二** 遇到的TIDYING的情况）
                        ctl.set(ctlOf(TERMINATED, 0));

                        termination.signalAll();
                    }
                    return;
                }
            } finally {
                mainLock.unlock();
            }
            // else retry on failed CAS
        }
    }

    private static boolean runStateAtLeast(int c, int s) {
        return c >= s;
    }
```
