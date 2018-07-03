1. [Exception]spring-boot Failed to start component [StandardServer[-1]]
> https://blog.csdn.net/lanmo555/article/details/51435534
2. Property 'driverClassName' threw exception; nested exception is java.lang.IllegalStateException: Could not load JDBC driver
> 没有导入数据库驱动包mysql-connector-java-8.0.11.jar。在mysql官网上下载mysql-connector-java-8.0.11.tar.gz，解压后获取jar包，然后导入到web工程中
3. 在xml中配置数据库时，数据库名称后面不能加斜杠
> \<property name="url" value="jdbc:mysql://localhost:3306/webDemo"/>
4. The superclass "javax.servlet.http.HttpServlet" was not found on the Java Build Path
> 需要在工程的build path下添加server runtime: https://www.cnblogs.com/achengmu/p/8082457.html

> mac下启动tomcat: cd到tomcat的安装路径/usr/local/apache-tomcat-7.0.88/bin，然后执行startup.sh

> eclipse中配置tomcat: https://blog.csdn.net/yerenyuan_pku/article/details/51830104
5. spring MVC 报错：java.lang.ClassNotFoundException: org.springframework.web.servlet.DispatcherServlet
> 在web.xml中，把<servlet-class>com.springframework.web.servlet.DispatcherServlet</servlet-class>修改成：
<servlet-class>com.springframework.web.servlet.DispatcherServlet</servlet-class>