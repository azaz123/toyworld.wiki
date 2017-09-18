![](https://github.com/azaz123/toyworld/blob/master/doc/images/read_flow.png)

读触发

T1 selector调度读事件，代表可写，将selectorkey放入可读队列,并且将selectorkey的hashcode放入读操作set。
如果后续还有可读事件，但是读操作set数据还存在，就不放入可读队列

T2 controler发现可读，先关闭selector的读事件调度，放入selectkey的hashcode到读操作追踪队列，然后触发reader放入线程池执行

读完成

C1 reader读操作完成后，会移除读操作set

读事件恢复

R1 controler轮询 读操作追踪队列和读操作set，当发现追踪队列的hashcode在读操作set中找不到了，此时会重新打开底层的读事件调度