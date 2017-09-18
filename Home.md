**NIO框架**

愿景

1 逻辑与数据分离，达到组件化

2 框架层与业务层分离，框架层提供接口供业务层接入

3 全面实践java8 lamda编程和流式编程（覆盖代码80%）

4 组件market,框架组件暂时不放在Market里面，业务层面以组件的形式放在market里面

**组件拆分**


reactor

绑定到一个thread,简单的循环，内部调用selector


selector

负责监听client接入，调用acceptor
负责读事件调度
负责写事件调度


acceptor

非常简单，注册的事情都不做了，直接放队列，让client regeistor去做注册的事情


client regeistor

绑定到一个thread,不断取client接入队列，进行注册工作
事件注册，创建client对象，绑定到key


controler

可读探测
可写和写请求探测
协调管控读写操作和底层selector调度


writer

写逻辑分离出来单独实现一个组件，这个一般是放在线程池运行，可以并行
负责写，写完或者不可写后，会设置队列，告知写操作完成
control和selector会被通知可以继续调度写逻辑


reader

读逻辑分离出来单独实现一个组件，这个一般是放在线程池运行，可以并行
负责读，读完或者BUFF读满后，调用业务层接口service chain，会设置队列，告知读操作完成
control和selector会被通知可以继续调度读逻辑
