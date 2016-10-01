1.加入jar包
spring-beans
<p>spring-context
spring-core
spring-expression
spring-web
spring-webmvc
spring-aop
commons-logging（SpringMVC做日志使用）
<p>
2.配置web.xml文件
即加入DispatcherServlet
初始化参数contextConfiguration
(配置一个DispatcherServlet的一个初始化参数：作用是配置SpringMVC的位置和名称)
classpath:springmvc.xml
load-on-startup属性
url为/表示可以应答所有请求
</p>
<p>
编写请求处理器
HelloWorld（Hanlder）
配置自动扫描的包
<context-component-scan/>
并标注@Controller
和@RequestMapping注解来映射请求
</p>
<p>
配置视图解析器,如何把handler方法返回值解析为实际物理视图
InternalResourceViewResolver
该视图解析器会做如下的解析，prefix+returnVal+suffix
通过这样的方式得到实际的物理视图，然后做转发操作
属性为：
prefix：/WEB-INF/views
suffix：.jsp
</p>






