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