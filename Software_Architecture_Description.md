# 设计思路
这个项目是个工具包，既然是工具包，当然就应该够小，不应该依赖太多的东西，避免和主项目发生冲突。基于这个原则，我们采用下面的实现方案：

### 设计模型
我们用最简单的设计模型，虽然我本人特别的偏好 <a href="http://www.cnblogs.com/netfocus/archive/2011/10/10/2204949.html"target="_blank">DDD模型</a>，但是，这是个工具项目，根本不存在什么复杂逻辑，所以嘛，我们就不折腾了，能简则简。嗯，实际上是木有任何设计模型，哈哈。

### Web服务
应该本项目需要尽量减少依赖，不能影响宿主项目，所以我们不可能说内嵌一个tomcat或者jetty这样的东西，实际上这样一个简单的工具也不需要tomcat那样如此多的功能，所以我们直接用jdk自带的HttpServer实现一个能处理http请求的服务就算了。

### MVC框架
这个项目反正功能简单，逻辑又不复杂，可以自己折腾一个超简单实现方式。
Web MVC的主流程：
1. 监听浏览器发过来的网络请求
1. 确定由那个action处理这个请求，并分发请求到这个action
1. action调用相关的service，并获得model对象
1. 将model和view模板合成为结果
1. 通过网络返回给浏览器


### 模板引擎的选用
http服务器是我们都自己写的，自然没法用jsp，所以必须用另外的模板引擎。但如果连模板引擎都自己写就太夸张了，严重违反我们想偷懒的原则，所以我们还是要用现成的模板引擎，我个人偏爱freemarker，所以，我们就用freemarker吧。这虽然是本项目产生了依赖包，但freemarker这样的东西一般不容易和宿主项目产生冲突，用就用吧。

### 其他依赖包
- commons-logging: 我们必须用logger，这个包是最通用的。
- fastjson: 页面上用到了ajax，我们至少需要衣蛾处理json的包，阿里集团贡献的这个json包真好用。

# 主要的package说明：
基础包名就是项目名了：```com.ynitq.utils.jmxInWeb```

## <a href="https://github.com/ynitq/JmxInWeb/blob/master/src/main/java/com/ynitq/utils/jmxInWeb/http" target="_blank">http</a>
- 我们用jdk自带的com.sun.net.httpserver.HttpServer来实现对http请求的监听和处理。这个package的代码包括了监听请求、解析和封装HttpRequest请求中的参数等。我们懒，没有处理Cookie的代码，连带的也没有SessionId，所以大家在Action中就不用想Session这样的东西了，本系统不支持....

- **TO 初学者:**
最好想办法了解一下为什么没有cookie后就没了SessionId，也没了session可用。这一段知识是所有语言的Web项目的基础知识，但这不是能在这里通过三言两语就说清楚的事情。首先，需要先了解一下cookie, SessionId, Session 讲的是啥东西...

- 主要流程：
    1. HttpAdaptor 在某个端口监听请求，请求中的参数由ParameterFilter负责分析，收到请求后将原始的请求交给ActionDispatcher分发
    2. ActionDispatcher收到原始的请求后，将数据封装成为MyHttpRequest，然后分发给对应的action，并将响应的结果返回给浏览器。

## <a href="https://github.com/ynitq/JmxInWeb/blob/master/src/main/java/com/ynitq/utils/jmxInWeb/mvc" target="_blank">mvc</a>

- 这里主要就是一些基类了，所有的action都基于BaseAction，BaseAction派生出负责处理页面请求的基类BasePageAction和负责处理ajax请求的基类BaseAjaxAction
- BaseAjaxAction 所有ajax的action基于该类，必须返回基于BaseJsonResponse的处理结果，然后将返回结果变成json格式给回浏览器
- BasePageAction 所有页面请求的基类，子类必须返回view的模板名，基类使用freemarker模板引擎根据返回的模板名生成结果页面


## <a href="https://github.com/ynitq/JmxInWeb/blob/master/src/main/java/com/ynitq/utils/jmxInWeb/service" target="_blank">service</a>

- 顾名思义了，就是放置service层的东西
- 因为我们没有用spring做构建，所以这里的大多数类都写成为单子实例
- MBeanService用的是经典的双判定式单子实例的写法，java初学者可看一下。


## <a href="https://github.com/ynitq/JmxInWeb/blob/master/src/main/java/com/ynitq/utils/jmxInWeb/models" target="_blank">models</a>

- 顾名思义，就是放model的包
- 为什么这个包下面的类不是以Model为后缀，而是以Vo为后缀？
- 因为我懒，我嫌Model这5个字母敲起来费劲，所以减为2个字母，View Object嘛，减写成为2个字母多省事啊。

## 还有其他的包，但我懒得写了....
