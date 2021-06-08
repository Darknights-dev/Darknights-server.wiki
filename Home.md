Welcome to the Darknights-server wiki!

这里将放置开发流程的说明

## 部署

在本机或远端服务器配置requirements内环境，确保数据库及服务器主进程上线后，使用mitmproxy转发游戏内请求至服务器特定端口，默认9444(建议nginx反代至9443)。

mitmproxy使用方法详见[这里](https://github.com/Tao0Lu/Arknights_Anti-addiction_Cheater)

## 抓包

当您使用mitmproxy时，您可以看到所有Flow，通过分析客户端请求以及服务器响应可以实现特定的服务器功能。

## 编写或改进代码

当您分析出一个请求所进行的具体操作时，您可以编写您自己的函数并提交pr。（请在pull之前先进行测试）