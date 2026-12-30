---
title: Ambari2.6（HDP2.6.5）安装记要
date: '2018-06-25 20:10:38'
url: 2018/06/25/ambari2-6（hdp2-6-5）安装记要/
categories:
  - data
  - ambari/hdp
tags:
  - ambari
  - hdp
  - centos7
---

本文介绍在 **CentOS 7** 环境下使用 Ambari2.5 (HDP2.6) 搭建大数据环境。

推荐使用如下脚本将 Ambari/HDP 相关软件包下到本地后配置 yum 源安装，在线安装速度太慢会经常遇到包找不到情况。

```sh
nohup wget -c http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.6.2.2/ambari.repo \
  https://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.6.2.2/ambari-2.6.2.2-centos7.tar.gz.md5 \
  http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.6.2.2/ambari-2.6.2.2-centos7.tar.gz \
  http://public-repo-1.hortonworks.com/HDP/centos7/2.x/updates/2.6.5.0/HDP-2.6.5.0-292.xml \
  http://public-repo-1.hortonworks.com/HDP/centos7/2.x/updates/2.6.5.0/hdp.repo \
  http://public-repo-1.hortonworks.com/HDP/centos7/2.x/updates/2.6.5.0/HDP-2.6.5.0-centos7-rpm.tar.gz \
  https://public-repo-1.hortonworks.com/HDP/centos7/2.x/updates/2.6.5.0/HDP-2.6.5.0-centos7-rpm.tar.gz.md5 \
  http://public-repo-1.hortonworks.com/HDP-UTILS-1.1.0.22/repos/centos7/HDP-UTILS-1.1.0.22-centos7.tar.gz \
  https://public-repo-1.hortonworks.com/HDP-UTILS-1.1.0.22/repos/centos7/HDP-UTILS-1.1.0.22-centos7.tar.gz.md5 \
  http://public-repo-1.hortonworks.com/HDP-GPL/centos7/2.x/updates/2.6.5.0/hdp.gpl.repo \
  http://public-repo-1.hortonworks.com/HDP-GPL/centos7/2.x/updates/2.6.5.0/HDP-GPL-2.6.5.0-centos7-gpl.tar.gz &
```

## CentOS 准备

### 安装 CentOS 7

- 安装时设置静态 IP
- 关闭 Kdump
- 关闭 Selinux
- 使用基础服务进行安装

### 安装相关软件包

挂载系统镜像

```sh
mkdir /media/CentOS
mount /dev/sr0 /media/CentOS
```

编辑 `/etc/yum.repos.d/CentOS-Media.repo` 启用本地存储库，修改 `enabled` 为 `1` 。

```sh

yum install vim ntp yum-utils createrepo yum-plugin-priorities scp curl unzip tar wget
```

## 安装前设置

### 调整系统资源限制

编辑 `/etc/systemd/system.conf`、`/etc/systemd/user.conf` 文件，修改如下：

```
DefaultLimitNOFILE=65536
```

### 设置 NTP

```sh
yum install -y ntp
systemctl enable ntpd
systemctl start ntpd
```

### 关闭系统防火墙

```sh
systemctl disable firewalld
service firewalld stop
```

### SELinux、PackageKit、umask

编辑 `/etc/sysconfig/selinux` ，设置`SELINUX=disabled`。

```sh
echo umask 0022 >> /etc/profile
```

编辑 `/etc/yum/pluginconf.d/refresh-packagekit.conf`

```
enabled=0
```

### 设置网络（DNS 和 NSCD）

所有节点都要设置。ambari 在安装时需要配置全域名，所以需要检查 DNS。为了减轻 DNS 的负担, 建议在节点里用 Name Service Caching Daemon (NSCD)

```
hostnamectl set-hostname ambari001
```

`vim /etc/hosts`

```
192.168.124.151   ambari001
192.168.124.152   ambari002
192.168.124.153   ambari003
```

`vim /etc/sysconfig/network`

```
NETWORKING=yes
HOSTNAME=ambari001
```

### 设置静态 IP 地址

编辑文件：`/etc/sysconfig/network-scripts/ifcfg-eth0`

```
TYPE="Ethernet"
ONBOOT="yes"
DEVICE="eth0"
BOOTPROTO="static"
IPADDR=192.168.124.151
NETMASK=255.255.255.0
GATEWAY=192.168.124.1
DNS1=61.128.128.68
NM_CONTROLLED=no
UUID="006cd5ef-034f-41aa-803c-5891c2241774"
```

### 关闭 python 的 https verify

在需要安装 Ambari 的所有节点编辑文件：`/etc/python/cert-verification.cfg`

```
[https]
verify=disable
```

**若修改后还遇到问题，编辑`/etc/ambari-agent/conf/ambari-agent.ini`文件，设置如下值（添加或修改，其它不变）**

```
[security]

force_https_protocol=PROTOCOL_TLSv1_2
```

然后重启 **ambari-agent**，`ambari-agent restart`。

### SSH 免密码登录

使用 root 账号登录 **Ambari Server** 主机并生成 SSH 私钥：

```sh
ssh-keygen
```

添加`authorized_keys 文件：

```sh
cd ~/.ssh
cat id_rsa.pub >> authorized_keys
```

修改 `~/.ssh` 目录 和 `~/.ssh/authorized_keys` 文件系统权限（注意：`~/.ssh/authorized_keys`文件权限必需为 600，不然免密码登录将失效）：

```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

将 `authorized_keys` 文件其复制到所有 **Ambari Agent** 主机**_（注意：有可能需要在 Agent 主机上创建 `.ssh` 目录）_**：

```sh
scp ~/.ssh/authorized_keys root@<remote.target.host>:~/.ssh/
```

_（请将 `<remote.target.host>` 替换为集群中每台 **Ambari Agent** 主机地址）_

验证每台主机免密码登录是否成功

```sh
ssh root@<remote.target.host>
```

### 本地 `ambari/hdp` yum 源设置（可选）

将 `ambari.repo` 文件入到 `/etc/yum.repo.d/` 目录，并将 `hdp.repos` 地址替换成你实际的本地 **yum** 服务地址。

我们可以使用 **Nginx** 来搭建 yum 服务，只需要注意相映路径即可。

**Nginx 配置 HDP YUM 源**

```sh
server {
  listen       80;
  server_name  public-repo-1.hortonworks.com hdp.repos;

  client_max_body_size 250m;

  proxy_read_timeout      3600;
  #proxy_connect_timeout   300;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

  root /opt/Downloads/HDP/repos;

  location / {
    autoindex on;
  }

}
```

**ambari.repo**

```
#VERSION_NUMBER=2.6.2.2-1
[ambari-2.6.2.2]
name=ambari Version - ambari-2.6.2.2
baseurl=http://hdp.repos/ambari/centos7/2.x/updates/2.6.2.2
gpgcheck=1
gpgkey=http://hdp.repos/ambari/centos7/2.x/updates/2.6.2.2/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins
enabled=1
priority=1
```

### 安装独立 PostgreSQL 数据库（可选）

```
rpm -ivh https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
sudo yum -y install postgresql96-server postgresql96-contrib
```

选择：**Enter advanced database configuration **，并选择 `[4] - PostgreSQL`。

#### 创建 ambari 用户和数据库

**创建用户和数据库**，`psql -h localhost -U postgres -d postgres`。

```sql
create user ambari encrypted password 'bigdata';
create database ambari owner=ambari template=template1;
create database hive owner=ambari template=template1;
create database oozie owner=ambari template=template1;
```

**设置默认 schema**，使用`ambari`用户登录到`ambari`数据库，`psql -h localhost -U ambari -d ambari -W`

```sql
set search_path to "$user",ambari;
```

**初始化表**

`psql -h localhost -U ambari -d ambari -f /var/lib/ambari-server/resources/Ambari-DDL-Postgres-CREATE.sql`

## 安装/设置 **ambari-server**

_为了一些不必要的麻烦，推荐关闭 selinux_

**Install**

```sh
yum install ambari-server
```

**配置 ambari-server**

```sh
ambari-server setup --java-home=/usr/local/java --jdbc-db=postgres --jdbc-driver=/usr/share/java/postgresql-jdbc.jar --enable-lzo-under-gpl-license --database=postgres --databasehost=hdp2001 --databaseport=5432 --databasename=ambari --postgresschema=ambari --databaseusername=ambari --databasepassword=bigdata
```

使用 `-j` 选项指定 JAVA_HOME 目录，这里推荐使用 Oracle JDK 1.8，并配置 [Java Cryptography Extension (JCE)](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) 。若不指定 `-j` 选项，ambari-server 将自动下载配置了 JCE 的 Oracle JDK 1.8 版本。

一切使用默认配置即可，当看到以下输出就代表 **Ambari Server** 配置成功：

```
...........
Adjusting ambari-server permissions and ownership...
Ambari Server 'setup' completed successfully.
```

## 安装/配置/部署集群

**启动 Ambari-server**

```sh
ambari-server start
```

打开浏览器登录网址：`[http://ambari001:8080](http://ambari001:8080)`（请使用你自己安装的 Ambari Server 地址）。

使用默认用户名/密码 `admin/admin` 登录，之后你可以修改它。

登录后首先创建我们的第一个大数据集群，点击 **Launch Install Wizard** 按钮创建集群。

![创建集群](/img/ambari_hdp/welcom_to_apache_ambari.png)

首先我们将需要给集群取一个名字，接下来将选择 **HDP** 的版本，这里我们选择 2.6 版本。

**_我们将使用本地源来安装 HDP _**，按图设置本地源地址：

- HDP-2.6: `http://hdp.repos/HDP/centos7/2.x/updates/2.6.5.0`
- HDP-UTILS-1.1.0.22: `http://hdp.repos/HDP-UTILS-1.1.0.22/repos/centos7`
- HDP-GPL: `http://hdp.repos/HDP-GPL/centos7/2.x/updates/2.6.5.0`

![选择版本并配置HDP](/img/ambari_hdp/select_version.png)
