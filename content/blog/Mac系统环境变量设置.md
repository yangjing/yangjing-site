---
title: Mac系统环境变量设置
date: '2013-05-13 00:41:06'
url: 2013/05/13/Mac系统环境变量设置/
lastmod: '2015-04-10 13:46:09'
categories:
  - unix/linux
tags:
  - mac
  - 环境变量
---
在Mac系统中，GUI程序并不会像Linux那样继承命令行设置的环境变量。若将在GUI程序中访问自定义环境变量，比如Intellij idea中。需要使用如下命令：

    $ launchctl setenv XXXXX /tmp/xxx

需要在系统重启和仍然生效，可把设置写入配置文件中`/etc/launched.conf`：

    setenv XXXXX /tmp/xxx
