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
        if (isRunning(c) && workQueue.offer(command)) {
            int recheck = ctl.get();
            if (! isRunning(recheck) && remove(command))
                reject(command);
            else if (workerCountOf(recheck) == 0)
                addWorker(null, false);
        }
        else if (!addWorker(command, false))
            reject(command);
    }

 private static int workerCountOf(int c)  { return c & CAPACITY; } //获取c的低29位值

 private static final int CAPACITY   = (1 << COUNT_BITS) - 1;  //0001 1111 ... 1111 (29个1)
```