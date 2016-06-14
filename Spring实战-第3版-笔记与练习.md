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