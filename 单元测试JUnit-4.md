## Fixture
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