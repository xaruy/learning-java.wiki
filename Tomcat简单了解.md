## Tomcat核心结构
![](https://raw.githubusercontent.com/xaruy/learning-java/master/resources/Tomcat%E6%80%BB%E4%BD%93%E7%BB%93%E6%9E%84.jpg)

* 两个核心组件Connector(连接器) 和 Container(容器);
* 多个 Connector 和一个 Container 就形成了一个 Service(服务); 
* Service 需要一个生存的环境Server(服务器);
* 整个 Tomcat 的生命周期由 Server 控制.

### Connector 组件
  * 接收浏览器的发过来的 tcp 连接请求
  * 建一个 Request 和 Response 对象分别用于和请求端交换数据
  * 产生一个线程来处理这个请求并把产生的 Request 和 Response 对象传给处理这个请求的线程

### Servlet 容器“Container”
  * Container 是容器的父接口，所有子容器都必须实现这个接口
  * 有四个子容器组件构成，分别是：Engine->Host->Context->Wrapper,它们是父子关系
    * 通常一个 Servlet class 对应一个 Wrapper
    * 有多个 Wrapper 要定义一个更高的 Container,如Context
    * Context 最重要的功能是管理它里面的 Servlet 实例
    * 要运行war程序时，需要Host容器来解析web.xml文件

### Service 
  * 一个 Service 可以设置多个 Connector，但是只有一个 Container 容器