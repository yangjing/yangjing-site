---
title: Play 2 示例（种子）项目
date: '2015-07-17 19:59:30'
url: 2015/07/17/Play2示例（种子）项目/
lastmod: '2015-07-18 08:32:51'
categories:
  - scala
tags:
  - scala
  - playframework
---
项目地址：[https://github.com/yangjing/play-seed](https://github.com/yangjing/play-seed)

- play 2
- slick 3
- slick-pg 0.9
- scalatest 2
- gulp
- redis
- postgresql 9.4

实现了简单的用户认证和`session`控制功能。采用`redis`来保存`session`值。自定义`play action`和`play filter`来判断`session`有效性和重设`session`。`session`使用`cookie`实现。

数据库层，使用`slick`和`slick-pg`来连接`PostgreSQL`。由`typesafe config`来定义连接参数。
[ps-util/src/main/resources/reference.conf](https://github.com/yangjing/play-seed/blob/master/ps-util/src/main/resources/reference.conf)。

定义play监听端口：`PlayKeys.playDefaultPort := 58082`。

修改相关配置后，执行如下命令生成数据库实例：

```
./sbt
[playSeed] $ testOnly me.yangjing.ps.data.record.SchemasTest
```

前端代码使用gulp管理，代码放在`static`目录。编译后的静态文件将保存在`public`

```
npm install
npm run build
```

访问：`http://localhost:58082/account/signup`注册账号
