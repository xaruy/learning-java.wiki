### 在 Spring 环境中进行单元测试做如下配置
* 使用 Junit4 测试框架，包括其 @Test 注释标签和相关的类和方法的定义
* 通过 @RunWith(SpringJUnit4ClassRunner.class) 来启动 Spring 对测试类的支持
* 通过 @ContextConfiguration 注释标签来指定 Spring 配置文件或者配置类的位置
* 通过 @Transactional 来启用自动的事务管理
* 使用 @Autowired 自动织入 Spring 的 bean 用来测试
实例：

```java
import static org.Junit.Assert.assertEquals; 

 import org.Junit.Test; 
 import org.Junit.runner.RunWith; 
 import org.Springframework.beans.factory.annotation.Autowired; 
 import org.Springframework.test.context.ContextConfiguration; 
 import org.Springframework.test.context.Junit4.SpringJUnit4ClassRunner; 
 import org.Springframework.transaction.annotation.Transactional; 

 import domain.Account; 

 @RunWith(SpringJUnit4ClassRunner.class) 
 @ContextConfiguration("/config/Spring-db1.xml") 
 @Transactional 
 public class AccountServiceTest1 { 
	 @Autowired 
	 private AccountService service; 
	
	 @Test 
	 public void testGetAcccountById() { 
 Account acct = Account.getAccount(1, "user01", 18, "M"); 
		 service.insertIfNotExist(acct); 
		 Account acct2 = service.getAccountById(1); 
		 assertEquals(acct,acct2); 
	 } 
 }
```

参考 ：http://www.ibm.com/developerworks/cn/java/j-lo-springunitest/#ibm-pcon