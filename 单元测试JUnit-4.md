### Fixture
1. 方法级别的Fixture,执行每个测试方法前后都会执行,使用`@Before` 和`@After`注解

  ```java
   // 初始化 Fixture 方法
   @Before 
   public void init(){ …… } 

  // 注销 Fixture 方法
  @After 
  public void destroy(){ …… }
 ```

2. 类级别的Fixture，仅会在该测试类的所有方法前后执行一次，使用`@BeforeClass`和`@AfterClass`注解

  ```java
   // 类级别 Fixture 初始化方法
   @BeforeClass 
   public static void dbInit(){ …… } 
	
   // 类级别 Fixture 注销方法
	   @AfterClass 
   public static void dbClose(){ …… }
  ```

### 异常以及时间测试
注解`org.junit.Test`参数`expected`和`timeout`
1. 参数 `expected` 代表测试方法期望抛出指定的异常

  ```java
   @Test(expected=UnsupportedDBVersionException.class) 
	   public void unsupportedDBCheck(){ 
      		……
   }
  ```
2. 参数 `timeout`指定被测试方法被允许运行的最长时间应该是多少,用于方法的性能测试

  ```java
   @Test(timeout=1000) 
	   public void selfXMLReader(){ 
		       ……
   }
  ```

### 忽略测试方法
JUnit 提供注解 org.junit.Ignore 用于暂时忽略某个测试方法
  
  ```java
   @ Ignore(“db is down”) 
   @Test(expected=UnsupportedDBVersionException.class) 
	   public void unsupportedDBCheck(){ 
       		……
   }
  ```

### 测试运行器
使用注解 `org.junit.runner.RunWith` 在测试类上显式的声明要使用的运行器

  ```java
   @RunWith(CustomTestRunner.class) 
   public class TestWordDealUtil { 
       ……
   }
  ```

### 测试套件
1. 创建一个空类作为测试套件的入口。
2. 使用注解 org.junit.runner.RunWith 和 org.junit.runners.Suite.SuiteClasses 修饰这个空类。
3. 将 org.junit.runners.Suite 作为参数传入注解 RunWith，以提示 JUnit 为此类使用套件运行器执行。
4. 将需要放入此测试套件的测试类组成数组作为注解 SuiteClasses 的参数。
5. 保证这个空类使用 public 修饰，而且存在公开的不带有任何参数的构造函数。

  ```java
   @RunWith(Suite.class) 
   @Suite.SuiteClasses({TestWordDealUtil.class}) 
   public class RunAllUtilTestsSuite { 
   }
  ```

### 参数化测试
1. 为准备使用参数化测试的测试类指定特殊的运行器 org.junit.runners.Parameterized。
2. 为测试类声明几个变量，分别用于存放期望值和测试所用数据。
3. 为测试类声明一个使用注解 org.junit.runners.Parameterized.Parameters 修饰的，返回值为 java.util.Collection 的公共静态方法，并在此方法中初始化所有需要测试的参数对。
4. 为测试类声明一个带有参数的公共构造函数，并在其中为第二个环节中声明的几个变量赋值。
5. 编写测试方法，使用定义的变量作为参数进行测试
  ```java
@RunWith(Parameterized.class) 
public class TestWordDealUtilWithParam { 

        private String expected; 
    
        private String target; 
    
        @Parameters 
        public static Collection words(){ 
            return Arrays.asList(new Object[][]{ 
                {"employee_info", "employeeInfo"},      // 测试一般的处理情况
                {null, null},                           // 测试 null 时的处理情况
                {"", ""},                               // 测试空字符串时的处理情况
                {"employee_info", "EmployeeInfo"},      // 测试当首字母大写时的情况
                {"employee_info_a", "employeeInfoA"},   // 测试当尾字母为大写时的情况
                {"employee_a_info", "employeeAInfo"}    // 测试多个相连字母大写时的情况
            }); 
        } 
    
         /** 
         * 参数化测试必须的构造函数
         * @param expected     期望的测试结果，对应参数集中的第一个参数
         * @param target     测试数据，对应参数集中的第二个参数
         */ 
        public TestWordDealUtilWithParam(String expected , String target){ 
            this.expected = expected; 
            this.target = target; 
        } 
    
         /** 
         * 测试将 Java 对象名称到数据库名称的转换
         */ 
        @Test public void wordFormat4DB(){ 
            assertEquals(expected, WordDealUtil.wordFormat4DB(target)); 
        } 
}
  ```