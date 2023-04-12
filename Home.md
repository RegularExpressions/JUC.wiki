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
