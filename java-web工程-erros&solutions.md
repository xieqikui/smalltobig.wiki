1. [Exception]spring-boot Failed to start component [StandardServer[-1]]
> https://blog.csdn.net/lanmo555/article/details/51435534
2. Property 'driverClassName' threw exception; nested exception is java.lang.IllegalStateException: Could not load JDBC driver
> 没有导入数据库驱动包mysql-connector-java-8.0.11.jar。在mysql官网上下载mysql-connector-java-8.0.11.tar.gz，解压后获取jar包，然后导入到web工程中
3. 在xml中配置数据库时，数据库名称后面不能加斜杠
> <property name="url" value="jdbc:mysql://localhost:3306/**webDemo**"></property>