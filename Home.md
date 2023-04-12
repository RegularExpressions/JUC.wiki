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