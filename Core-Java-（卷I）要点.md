# 《Java核心技术（卷I）》

## 1. Java程序设计概述
  * 简单、面向对象、安全、可移植、解释型、高性能、多线程、动态性等特点

## 2. Java程序设计环境
  * JDK安装、开发环境配置等

## 3. Java的基本程序设计结构
  * 数据类型
    1. 整型
       * int     4字节    -2 147 483 648 ~ 2 147 483 647
       * shot    2字节    -32 768 ~ 32 767
       * long    8字节    -9 223 372 036 854 775 808 ~ 9 223 372 036 854 775 807
       * byte    1字节    -128 ~ 127
    2. 浮点类型
       * float   4字节   大约 ±3.402 823 47E + 38F
       * double  8字节   大约 ±1.797 693 134 862 315 70E + 308  （多数情况下使用double）
    3. char类型
       * 表示单个字符。 UTF-16 编码所以 Unicode代码点。
    4. boolean类型

  * 常量
    * 使用 final 修饰
    * 通常使用static final 修饰一个类常量

  * 运算符
    * 数值类型之间自动转换
        * if 两个操作数中有一个double,另一个转换为double;
        * else if 其中一个是float,另一个转换为float;
        * else if 其中一个是long ,另一个转换为long;
        * else 其中一个是int,另一个转换为int.
        * 整型转换为浮点型可能会有精度丢失。
    * 强制类型转换
       * 会直接截断精度信息数值
       * 通过 Math.round()方法,可取得四舍五入的转换值
    * 括号与运算符级别
      * 除右运算符外，同一级别运算符从左往右依次计算
      * 注意右运算符： += 、 -= 、 ?:  等等 从右往左计算
    * 枚举类型
      * 声明枚举类型的变量只能是定义集合里的值或者null

  * 字符串
     * Java 字符串就是Unicode字符序列
     * Java字符串是不可变字符串
     * ==比较字符串否是同一空间位置，equals()方法是比较字符串内容是否相等
     * 空串""是长度为0的字符串，是一个Java对象
     * String变量 = null,表示没有对象关联该变量
     * 使用 StringBuilder类构建需要经常拼接的字符串，减少内存开支。

  * 大数值
    * 任意长度数字序列的数值
      * BigInteger 实现任意精度的整数运算
      * BigDecimal 实现任意精度的浮点数运算

## 4. 对象与类
  * 类之间的关系
     * 依赖（uses-a） 应尽可能减少类的相互依赖
     * 聚合（或关联 has-a）
     * 继承 （is-a）
  * 静态域与静态方法
     * 使用 static 修饰 ，静态域属于类，所有的对象共用这个静态域
  * 对象构造
     * 默认域初始化 ，如果构造器没有给域赋初值，默认赋值：数值为0，布尔值为false,对象引用为null.
     * 当类有一个有参数的构造器时并且没有提供无参构造器，在构造对象时不能调用无参构造器，否则会产生错误。
     * 初始化块，用｛｝包裹，只要构造对象就会被执行。

## 5. 继承
  * 多态，一个超类变量既可以引用超类，也可以引用该超类的任意子类
  * final修饰的类和方法，阻止继承

    `final class Executive extends Manager { ... }`

  * 类的强制类型转换，可以使用 instanceof 运算符进行检查是否能够成功转换
    ```java
     
     if(staff[1] instanceof Manager){
         Manager boss = (Manager) staff[1];
     }
    ```

  * 抽象类与抽象方法，使用`abstract`关键字修饰。包含抽象方法的类必须被声明为抽象类
   ```java
    abstract class Person{
        ...
        public abstract String getDescription();
    }
   ```
  * Object:所有类的超类
    * 可以使用Object类型的变量引用任何类型的变量
      ```java

       Object obj = new Employee();
       Employee emp = (Employee)obj;
     ```
    * equals()方法 检查两个对象是否相等，默认是比较两个对象是否有相同的引用，如果要比较两个对象状态相等，需要自己重写。
    * hashCode()方法 Object类中，默认hashCode值为对象的存储地址，如果要重写equals，就必须重写定义hashCode方法。
      ```java

      public int hasCode(){
          return Objects.hash(name,salary,hireDay);
      }
     ```
  * 泛型数组列表 ArrayList ,解决数组不能改变大小的问题
    ```java

    ArrayList<Employee> staff = new ArrayList<>();
   ```
   使用`add()`方法添加元素进数组列表中
   ```java

   staff.add(new Employee());
  ```
  `size()`方法返回数组列表实际元素数目
   ```java

    staff.size();
   ```
   _ArrayList 对插入和删除操作效率比较低，有经常的操作建议使用链表_

  * 对象包装器与自动装箱、拆箱 包装器：`Integer` `Long` `Float` `Double` `Short` `Byte` `Character` `Void` `Boolean`
  
  * 参数数量可变的方法
    ```java

    public void max(double... values){
        double largest = Double.MIN_VALUE;
        for(double v : values) if(v> largest) largest = v;
        return largest;
    }
    double m = max(3.1, 40.4, -5);
   ```
   double... 表示传人double[]数组,编译器将 new double[]{3.1, 40.4, -5}传给max方法

  * 枚举类 Enum
   ```java

    public enum Size{
        SMALL("S"),MEDIUM("M"),LARGE("L"),EXTRA_LARGE("XL");
        private String abbreviation;
        private Size(String abbreviation) { this.abbreviation = abbreviation; }
        public String getAbbreviation() { return abbreviation; }
    }
   ```
   values()方法返回全部枚举值的数组

   `
    Size[] s = Size.values();
   `

  * 反射
     * Class类
      
      `Object.getClass()`返回一个Class类型实例，`Class.getName()`方法返回类的名字，静态方法forName()获取对应类名的Class对象
      ```java

       Class c  = e.getClass()
       String n = c.getName();
       String className = "java.util.Date";
       Class cl = Class.forName(className);
     ```

     * 'newInstance()'方法快速创建一个类的实例
     ```java

     String s = "java.util.Date";
     Object m = Class.forName(s).newInstance();
     ```

     * 利用反射分析类的能力

      `java.lang.reflect`包中三个类：`Field` `Method` `Constructor`,分别描述类的域，方法和构造器

## 6. 接口与内部类
  * 接口中的方法默认为public
  * 对象克隆 `clone()`，属于Object类中的`protected`方法
    ```java

    Employee original = new Employee();
    Employee copy1 = original; //引用同一个对象，改变其中一个状态，另一个同时改变
    Employee copy2 = original.clone();//复制一个新的对象，各自改变状态不影响。但只是“浅拷贝”，包含的内部对象还是指向同一空间
   ```
    标记接口`Cloneable`,在使用对象克隆时应该实现这个接口，并将`clone`重写定义为public,调用`super.clone();`
    
    ```java
    //实现浅拷贝
    class Employee implements Cloneable{
        ...
        public Employee clone() throws CloneNotSupportedException{
            return(Employee) super.clone();
        }
    }

    //实现深拷贝
    class Employee implements Cloneable{
        Date hierDay;//内部可变对象域
        ...
        public Employee clone() throws CloneNotSupportedException{
            Emloyee cloned = (Employee) super.clone();
            cloned.hierDay = (Date) hireDay.clone(); //同时拷贝内部的可变对象域
            return cloned;
        }
    }
   ```

## 7. 异常、断言、日志和调试
  * 异常 所有异常都由`Throwable`继承而来,分为Error和Exception
    * Error 描述运行时系统的内部错误和资源耗尽错误，除了告知用户，并尽力使程序安全退出，无能为力做其他事
    * Exception 分为派生于 `RuntimeException` 和其它分支异常
      * `RuntimeException`  由程序错误导致的异常
         类型转换错误、数组访问越界、访问空指针等
      * 其它异常
         试图打开文件尾部后面读取数据、试图打开不存在的文件、试图根据字符串查找一个不存在的Class对象等
    * 派生于Error和RuntimeException的异常为未检查(unchecked)异常,其他异常为已检查(checked)异常   
      * 一个方法必须声明所有可能抛出的已检查异常，否则编译器会给出错误信息。而未检查异常要么是无能为力的Error，要么是应该避免发生的RuntimeException。
    * 创建异常类 继承`Exception`类或其子类
      ```java
       //创建异常
       class FileFormatException exends IOException{
           public FileFormatException() {}
           public FileFormatException(String gripe) {//带有描述信息的构造器
               super(gripe);
           }
       }

      //抛出异常
      String readData(BufferedReader in) throws FileFormatException{
          ...
          while(...){
              if(ch == -1) {
                  if(n < len) { throw new FileFormatException();}
              }
          }
      }
      ```
    * 捕获异常 `try/catch` 语句块  
  * 记录日志

## 12. 泛型程序设计
  `ArrayList<String> files = new ArrayList<>();`

## 13. 集合
  * 使用java类库实现数据结构
  * 集合接口
    * 队列接口 `interface Queue<E>`,有两种实现：
      1. 循环数组 `ArrayDeque`类
      2. 链表     `LinkedList`类
    * 集合类的基本接口为 `Collection` ,包含两个主要方法
     ```java

      public interface Collection<E> {
          bolean add(E element); //向集合添加元素
          Iterator<E> iterator(); //返回一个实现Iterator接口的对象
      }
     ```
     迭代器接口
     ```java

      public interface Iterator<E> {
          E next();//逐个访问集合中的元素
          boolean hasNext();//检查是否存在下一个元素
          void remove();//删除元素
      }
     ```
     使用for each循环
     ```java

     Collection<String> c = ...;
     for(String element : c) {...};
     ```
     _任何实现了`Iterable`接口的对象都可以使用 for each循环，Collection接口扩展了Iterable接口，所有标准类库中的任何集合都可以使用for each_
     ```java

     public interface Iterable<E> {
         Iterator<E> iterator(); //Iterable只包含这一个方法
     }
     ```
  * 具体集合
    * 链表 实现`List`接口的`LinkedList`类 ，`LinkedList.add`方法只能将对象添加到链表尾部
      有序集合 提供`ListIterator`接口,包含add方法，能够从任何位置插入对象
      ```java

      interface ListIterator<E> extends Iterator<E> {
          void add(E element);
          E previous(); //反向遍历链表
          boolean hasPrevious();
          void set(E newElement)();取代上一个遍历的元素
          ...
      }
      ```
    * 数组列表 实现`List`接口的`ArrayList`类
      Vector同步所有方法，消耗大量时间，可以用两个线程安全的访问。ArrayList不同步方法。
    * 散列集 无序集合
      查找元素快，但没有顺序    
      散列表（hash table）为每个对象计算出一个整数散列码（hash code）
      `HashSet`类实现了基于散列表的集
    * 数集 `TreeSet` 类，有序集合
  * 集合框架

    ![](https://raw.githubusercontent.com/xaruy/learning-java/master/resources/%E9%9B%86%E5%90%88%E6%A1%86%E6%9E%B6.jpg)
  
## 14. 多线程
* 进程有一整套独立的变量，线程则共享数据