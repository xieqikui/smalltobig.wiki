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
6. Several ports (8005, 8080, 8009) required by Tomcat v7.0 Server at localhost are already in use. The server may already be running in another process, or a system process may be using the port. To start this server you will need to stop the other process or change the port number(s)
> localhost:bin xiaofeiyu$ netstat -an | grep 8080
tcp46      0      0  *.8080                 *.*                    LISTEN     
localhost:bin xiaofeiyu$ netstat -an | grep 8005
tcp4       0      0  127.0.0.1.8005         *.*                    LISTEN     
localhost:bin xiaofeiyu$ netstat -an | grep 8009
tcp46      0      0  *.8009                 *.*                    LISTEN

> 或者
localhost:bin xiaofeiyu$ sudo lsof -i -P | grep -i "listen"
Password:
mysqld      88         _mysql   19u  IPv6 0x310d6bce5e46ce65      0t0  TCP *:3306 (LISTEN)
mysqld      88         _mysql   22u  IPv6 0x310d6bce5e46dfa5      0t0  TCP *:33060 (LISTEN)
xartstora  178           root    3u  IPv4 0x310d6bce5e25f4cd      0t0  TCP *:61500 (LISTEN)
xartstora  178           root    4u  IPv6 0x310d6bce5e4707e5      0t0  TCP *:61500 (LISTEN)
rapportd   371      xiaofeiyu    3u  IPv4 0x310d6bce6ae4ee2d      0t0  TCP *:57535 (LISTEN)
rapportd   371      xiaofeiyu    4u  IPv6 0x310d6bce63866225      0t0  TCP *:57535 (LISTEN)
cupsd     1740           root    5u  IPv6 0x310d6bce63865c65      0t0  TCP localhost:631 (LISTEN)
cupsd     1740           root    6u  IPv4 0x310d6bce6ae4d20d      0t0  TCP localhost:631 (LISTEN)
java      7578           root   46u  IPv6 0x310d6bce63862e65      0t0  TCP *:8080 (LISTEN)
java      7578           root   47u  IPv6 0x310d6bce638656a5      0t0  TCP *:8009 (LISTEN)
java      7578           root   52u  IPv6 0x310d6bce63863fa5      0t0  TCP localhost:8005 (LISTEN)

> 关掉进程：
localhost:bin xiaofeiyu$ sudo kill -9 7578
localhost:bin xiaofeiyu$ sudo lsof -i -P | grep -i "listen"
mysqld      88         _mysql   19u  IPv6 0x310d6bce5e46ce65      0t0  TCP *:3306 (LISTEN)
mysqld      88         _mysql   22u  IPv6 0x310d6bce5e46dfa5      0t0  TCP *:33060 (LISTEN)
xartstora  178           root    3u  IPv4 0x310d6bce5e25f4cd      0t0  TCP *:61500 (LISTEN)
xartstora  178           root    4u  IPv6 0x310d6bce5e4707e5      0t0  TCP *:61500 (LISTEN)
rapportd   371      xiaofeiyu    3u  IPv4 0x310d6bce6ae4ee2d      0t0  TCP *:57535 (LISTEN)
rapportd   371      xiaofeiyu    4u  IPv6 0x310d6bce63866225      0t0  TCP *:57535 (LISTEN)
cupsd     1740           root    5u  IPv6 0x310d6bce63865c65      0t0  TCP localhost:631 (LISTEN)
cupsd     1740           root    6u  IPv4 0x310d6bce6ae4d20d      0t0  TCP localhost:631 (LISTEN)