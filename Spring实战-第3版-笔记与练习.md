# Spring实战 第3版

_**PS.每个实例使用Maven管理，能够独立运行**_

## 第一章 Spring之旅
### 主要内容
* 依赖注入
* 应用AOP
* Spring容器与上下文
* 管理bean
* Spring其他特性

运行实例：[knights](https://github.com/xaruy/learning-java/tree/master/knights)

## 第二章 装配Bean
### 主要内容
* 构造器注入和属性注入
* 工厂方法创建bean
* bean的作用域 scope属性，默认是singletion
* 装配集合
* SpEL表达式

运行实例：[springidol](https://github.com/xaruy/learning-java/tree/master/springidol)

## 第三章 最小化Spring XML配置
### 主要内容
* bean的自动装配 byName, byType, contructor, autodetect
* 使用注解装配，XML中使用<context:annotation-config>元素，在所在属性上使用@Autowired注解，Spring尝试用byType自动装配
* 使用限定器@Qualifier,解决装配歧义问题
* 注解配置，默认禁用注解装配，开启<context:component-scan> 自动检测bean
* 基于java的spring配置

运行实例：[auto-springidol](https://github.com/xaruy/learning-java/tree/master/auto-springidol)

## 第四章 面向切面的Spring
### 主要内容
* AOP主要概念：通知（Advice）、连接点（Joinpoint）、切点（Poincut）、切面（Aspect）是通知+切点、引入（Introduction）、织入（Weaving）
* Spring只支持对方法的连接点，如果需要更细粒度的连接点，需要注入到AspectJ切面中
* 通知和切点解决了：做什么、什么时候和在何处的问题
* 使用AspectJ的切点表达式语言定义切点
* 使用注解引入切面

运行实例：[aop-springidol](https://github.com/xaruy/learning-java/tree/master/aop-springidol)

## 第五章 征服数据库
* DAO通过接口方式与服务层实现松耦合
* Spring JDBC提供多数数据库访问异常，并且与持久化框架无关
* Spring JDBC采用了非检查性异常类型，因此不需要catch代码块
* Spring 将数据访问过程中固定的和可变的部分划分为模版(template)和回调(callback)
* 在实际应用中建议通过服务器的JNDI连接池中获取连接的数据源
* _SimpleJdbcDaoSupport 及 SimpleJdbcTemplate已经在pring3.1中被废弃,由JdbcDaoSupport 或NamedParameterJdbcDaoSupport(派生于JdbcDaoSupport)代替_

运行实例：

[传统JDBC模式](https://github.com/xaruy/learning-java/tree/master/spitter-jdbc)

[运用JDBC模版](https://github.com/xaruy/learning-java/tree/master/spitter-jdbc-template)

[集成Hibernate](https://github.com/xaruy/learning-java/tree/master/spitter-hibernate)

## 第六章 事务管理
* 事务的ACID特性
* 编码式和声明式事务管理的支持
* spring 提供多种事务管理器充当特定平台的事务实现门面
* 两种事务实现的优缺点
* 声明式事务的5个属性控制管理事务策略

## 第七章 使用MVC构建Web应用程序
* 所有请求经由前端控制器 DispatcherServlet分配给Spring 控制器
* 处理器映射通过url请求来分发给对应的控制器
* 对静态资源的处理使用 <mvc:resources>元素
* 配置注解将请求映射给控制器和控制方法使用@RequestMapping
* 解析视图，Spring自带多个视图解析器，约定优于配置的开发模式
* 使用Apache Tiles页面布局管理器

运行实例 [spitter-mvc](https://github.com/xaruy/learning-java/tree/master/spitter-mvc)