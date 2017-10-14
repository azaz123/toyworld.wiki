2 service组件



service组件由 协议组件+servicehanlde组成


serviccehandle通过 协议组件的Bindhandle函数完成handle的捆绑



2.1 如何开发



2.1.1协议组件



nio框架和协议层传递数据



public class serviceparams {


	  public clientsession session;


	  public Object bindObj;


	  public byte[] out;


}




session:内部有接收数据（getreaddata），发送数据（write）的函数


bindobj:用户协议层和服务层之间的数据传递，这个地方往往是需要配套的对象类型，例如http 协议组件传递response对象给service handle处理


out:用于service handle返回数据到协议组件，协议组件后续会将这些数据返回给客户端



定义协议组件类



(1) 继承netprotocol类，并实现protocol接口


(2) 实现void Excute(serviceparams params) 方法，nio框架会收到数据后调用


(3) 实现decode和encode函数，用于编解码，也可以不实现。根据用户的需求而定





2.1.2 servicehandle组件



参数传递


(1)同样是用serviceparams




定义servicehandle组件类


(1)实现servicehandle接口





2.2 如何部署


2.2.1 service组件部署



marketcomconf.yml文件范例




modulerootpath: pathvalue


protocolmodules: 


    - minihttp: org.toyworld.protocol.http.minihttp


    - liner: org.toyworld.protocol.line.liner


handlemodules: 


    - minihttphandle: org.toyworld.testhandle.testhandle


    - sthttphandle: org.toyworld.st.handle.myhandleonhttp


    - srawdatahandle: org.toyworld.st.handle.myhandleonrawdata






modulerootpath-------定义jar包的路径



protocolmodules-----协议组件


组件名: 组件路径（包括包名）



handlemodules------ servicehandle组件


组件名: 组件路径（包括包名）



marketcomconf.yml 放入conf目录即可


程序启动market模块会去根据配置文件利用发射机制预加载对象到内存中

