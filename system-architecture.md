**Nio框架**

1 基于jdk8开发

2 运行模式为nio框架加用户定制service组件

3 nio框架采用函数式编程风格编写

4 设计toymarket模块，负责管理用户定制的service组件，通过反射加yml配置文件的方式管理

5 nio框架会通过用户指定的规则，从toymarket拉取组件，并按照用户自定义规则组装


![](https://github.com/azaz123/toyworld/blob/master/doc/images/system.png)

模块一：niotoy (reactor selector acceptor controlor clientregeistor)

这个是nio核心模块，原理说明请参照niotoy章节






模块二：toymarket (组件市场)

1 通过yml配置文件和java反射机制实现一个组件市场，读取配置文件，通过反射机制预加载对象到内存中
后续会由servicemgr功能模块拉取并去组装






模块三：sessionmgr(负责管理session的生命周期)

1 session是一个核心概念，负责整合与客户端交互的一系列资源和逻辑，包括各种状态的描述信息

2 当一个客户端connect以后，niotoy中的clientregeistor线程会用sessionmgr组件去创建session

(1)绑定nio writer,reader组件，这两个组件暂时不支持定制化，这两个组件分别处理具体的读和写socket逻辑

(2)创建一些和writer和reader配套的资源，配合完成读写操作

(3)绑定业务组件到session中，这个工作是由servicemgr完成







模块四：servicemgr(负责绑定业务组件到session，会通过toymarket去获取已经预加载的对象)

1 这个功能模块是负责绑定业务组件到session，这个地方可以设计一套通用规则来实现多样性绑定（暂时还只是简单的规则）
例如根据客户端IP地址的不同走不通的service.



