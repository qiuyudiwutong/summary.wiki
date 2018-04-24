AnyProxy
-
AnyProxy是一个开放式的HTTP代理服务器。

相关链接： [官网](http://anyproxy.io/cn/)  [github](https://github.com/alibaba/anyproxy)

在此简单介绍初级抓包功能使用方法：

>**安装**

   <small>对于Debian或者Ubuntu系统，在安装AnyProxy之前，可能还需要安装 nodejs-legacy</small>
    
`sudo apt-get install nodejs-legacy`
   
   <small>然后，安装AnyProxy</small>
 
 `npm install -g anyproxy`
 
 
 >**启动**
 
 <small>~PC命令行启动AnyProxy，默认端口号8001</small>
 
 `anyproxy`
 
 <small>~同局域网内的终端设备，设置无线代理为pc端 默认端口为8001</small>
 <small>~PC端网页访问[http://127.0.0.1:8002](http://127.0.0.1:8002)web界面上能看到所有的请求信息</small>
 <small>~默认不对https请求做处理，下方注意内容有配置抓取https的方法</small>

 >**其他命令**
 
 <small>配置启动端口，如1080端口启动</small>
 
 `anyproxy --port 1080`


 >**注意**
 
 <small>AnyProxy默认不对https请求做处理，如需看到明文信息，需要配置CA证书</small>
 
 <small>解析https请求的原理是中间人攻击（man-in-the-middle），用户必须信任AnyProxy生成的CA证书，才能进行后续流程</small>
 
 `方法： 访问http://127.0.0.1:8002页面,页面左侧有RootCA按钮，点开后可手机扫码安装`

>**已知问题**
 
<small>暂不支持ws的抓取</small>