![](https://github.com/azaz123/toyworld/blob/master/doc/images/write_flow.png)

写触发

t1 selector调度写事件，代表可写，将selectorkey放入可写队列,并且将selectorkey的hashcode放入写操作set。
如果后续还有可写事件，但是写操作set数据还存在，就不放入可写队列

t2 service chain业务方，有写需求，提交写数据（写数据是放在selectorkey绑定的对象里面），并会向write request队列放入写请求，也是放入selectorkey

t3 controler发现有写请求，并且可写，先关闭selector的写事件调度，放入selectkey的hashcode到写操作追踪队列，然后触发writer放入线程池执行

写完成

c1 writer写操作完成后，会移除写操作set


写事件恢复

r1 controler轮询 写操作追踪队列和写操作set，当发现追踪队列的hashcode在写操作set中找不到了，此时会重新打开底层的写事件调度