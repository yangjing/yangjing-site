---
title: Scala实战-通过微信聊天窗口实现应答式点餐 1：连接微信API
date: '2015-08-15 09:09:46'
url: 2015/08/15/Scala实战-通过微信聊天窗口实现应答式点餐_1：连接微信API/
categories:
  - scala
tags:
  - scala
  - 微信开发
---

**当前代码tag: v0.0.1，[https://github.com/yangjing/wechat-meal/tree/v0.0.1](https://github.com/yangjing/wechat-meal/tree/v0.0.1)**

微信公众号提供了详尽的API文档说明，提供了明文和加密两种接入方式。这里，我们选择加密的接入方式[微信公众号接入指南](http://mp.weixin.qq.com/wiki/17/2d4265491f12608cd170a95559800f2d.html)。

本此实战的代码部署到了`Heroku`，读者也可以下载代码尝试部署到`Heroku`并连接微信公众号。本章末尾讲讲述`Heroku`的部署及怎样与微信公众号连接。


## 微信API

现在主要的功能是实现与微信公众号的连接，我们将在微信里实现一个`echo`功能。就是用户在公众号聊天窗口里输入一段文本，系统原样返回。

连接微信API的代码[`WeixinCtrl`](https://github.com/yangjing/wechat-meal/blob/v0.0.1/app/controllers/api/WeixinCtrl.scala)。微信公众号的连接分两个部分：

1. 验证服务器地址有效性
   这个接口为`WeixinCtrl.get`方法，用户校验服务器的有效性

2. 依据接口文档实现业务逻辑
   这个接口为`WeixinCtrl.post`方法，通过微信公众号聊天窗口发送的各类消息都会发送的这里。

代码[`WeixinService`](https://github.com/yangjing/wechat-meal/blob/master/platform/src/main/scala/me/yangjing/wechatmeal/service/WeixinService.scala)是所以微信API相关功能实现的入口，现在提供了签名校验、加密消息和解密消息功能。

在`WeixinCtrl`控制器中，我们将收到的微信公众号消息原样返回给用户：

```scala
  def post = Action.async(parse.tolerantText) { request =>
    def getBody = ......

    def responseContent(body: String) = {
      val node = scala.xml.XML.loadString(body)
      OrdinaryMessage.msgType(node) match {
        case MessageTypes.Event => // event
          ......
        case _ => // message
          getContent(node)
      }
    }

    for {
      body <- getBody
      resp <- responseContent(body)
    } yield {
      Ok(resp).withHeaders("Content-Type" -> "application/xml; charset=UTF-8")
    }
  }

  private def getContent(node: Elem, reply: String = ""): Future[String] = {
    val msg = OrdinaryMessage(node)
    val newTs = Utils.currentTimeSeconds()
    val replyContent =
      if (StringUtils.isEmpty(reply)) {
        msg.contentOption getOrElse "欢迎关注羊八井花园"
      } else {
        reply
      }
    val respStr = OrdinaryTextResponse(msg.fromUserName, msg.toUserName, newTs, replyContent).stringify()
    weixinService.encryptMsg(respStr, newTs, Utils.randomString(8))
  }
```




## `Play 2`的依赖注入

从`Play 2.4`开始，官方推荐使用依赖注入的方式定义路由和服务了，`Play`使用了一个`Java`标准注入方式的实现：`Guice`。

```scala
@Singleton
class WeixinCtrl @Inject()(weixinService: WeixinService) extends Controller with BaseController {
  def get(signature: String, echostr: String, timestamp: String, nonce: String) = Action.async { request =>
    logger.debug(request.rawQueryString)

    weixinService.validateSign(timestamp, nonce).map {
      case `signature` => Ok(echostr)
      case s =>
        logger.error(s"$s not match $signature")
        BadRequest
    }
  }
......
```

`@singleton`注解表示这个控制器将做为单例存在于整个应用生命周期，默认情况是每次调用时都会重新生成一个。

在`Play`中，注入依赖的方式和Java很不一样，它是在`scala`类定义的主构造器中注入的，而`Java`代码中我们一般是在类的私用属性变量上进行注入。`@Inject()`是一个特殊的语法，用于修饰构造函数，之后的参数实例将由注解框架自动注入。在这里，`weixinService`这个服务就由系统框架注入了，我们不需要手动管理它的生命周期。


## 部署代码到[`Heroku`](https://www.heroku.com)

到`Heroku`官网[https://www.heroku.com](https://www.heroku.com)注册开发者账号。

- 登陆`Heroku`的Dashboard，点击屏幕右上方的`+`号按钮添加新应用。
- 安装[`Heroku Toolbelt`](https://toolbelt.heroku.com/)，支持`Mac`、`Linux`和`Windows`系统。
- 有3种部署代码到`Heroku`的方式：
  - 通过`Toolbelt`用`Git`方式提交
  - 连接到你的`Github`代码库
  - 通过`Dropbox`提交。

这里选择了通过`Toolbelt`手动提交到`Heroku`的GIT代码库的方式。

1. 添加新的或已存的项目到`GIT`版本库

```shell
$ cd wechat-meal/
$ git init
$ heroku git:remote -a wechat-meal
```

2. 部署应用

```shell
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```


## 连接微信公众号

程序使用“加密连接”的方式，示例代码已经整合了微信提供的`Java版`加密、解密功能。

![配置微信接口参数](_images/wechat-dev-conn.png)

在`URL(服务器地址)`配置好连接微信API的服务地址，这里注意需要使用http协议（必需为80端口）。设置好`Token(令牌)`和`EncodingAESKey(消息加解密密钥)`，并选择“安全模式”。

当全部配置都设置好后就可以点击“提交”按钮了。若微信API校验成功，这时你从公众号的聊天窗口输入一段文本，公众号应该会回显你的输入内容。


## 目录

1. [Scala实战-通过微信聊天窗口实现应答式点餐 0](http://www.yangjing.me/post/scala/Scala%E5%AE%9E%E6%88%98-%E9%80%9A%E8%BF%87%E5%BE%AE%E4%BF%A1%E8%81%8A%E5%A4%A9%E7%AA%97%E5%8F%A3%E5%AE%9E%E7%8E%B0%E5%BA%94%E7%AD%94%E5%BC%8F%E7%82%B9%E9%A4%90_0%EF%BC%9A%E4%BB%8B%E7%BB%8D.html)
2. [Scala实战-通过微信聊天窗口实现应答式点餐 1：连接微信API](http://www.yangjing.me/post/scala/Scala%E5%AE%9E%E6%88%98-%E9%80%9A%E8%BF%87%E5%BE%AE%E4%BF%A1%E8%81%8A%E5%A4%A9%E7%AA%97%E5%8F%A3%E5%AE%9E%E7%8E%B0%E5%BA%94%E7%AD%94%E5%BC%8F%E7%82%B9%E9%A4%90_1%EF%BC%9A%E8%BF%9E%E6%8E%A5%E5%BE%AE%E4%BF%A1API.html)
