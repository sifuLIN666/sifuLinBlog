+++
title = 'Mariadb编译指南'
date = 2026-12-19
draft = false
slug = 'mariadb编译指南'
summary = 'Article Description'
tags = ["mysql","mariadb","debian"]
categories = ["从mysql到csv"]
series = ["mariadb配置指北"]
math = false
toc = true
comments = true
+++

## 缘起
之前的博客记录到我是只会apt install的废物, 不再是如此了! 这回真的~~精通纯手动安装的我~~要来教一手古法编译mariadb, 本篇是编译教程, [配置教程](https://vercel-blog.sifulin.top/zh-cn/2025/01/11/maridb-configuration/)看这里。

## 编译

```bash
apt update && apt upgrade -y
apt install -y build-essential cmake libncurses-dev bison libssl-dev libboost-dev libaio-dev git libreadline-dev zlib1g-dev libpcre2-dev libsystemd-dev

# 进入系统源码目录
tar -zxvf mariadb*.tar.gz
rm -rf mariadb*.tar.gz
cd mariadb*

# 创建独立编译目录（源码外编译，干净无冲突）
mkdir build && cd build

cmake .. \
-DCMAKE_INSTALL_PREFIX=/opt/mariadb \
-DMYSQL_DATADIR=/opt/mariadb-data \
-DWITH_INNOBASE_STORAGE_ENGINE=1 \
-DWITH_ARCHIVE_STORAGE_ENGINE=1 \
-DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
-DWITH_PARTITION_STORAGE_ENGINE=1 \
-DWITHOUT_MROONGA_STORAGE_ENGINE=1 \
-DWITH_READLINE=1 \
-DWITH_SSL=system \
-DWITH_ZLIB=system \
-DWITH_PCRE=system \
-DWITH_LIBWRAP=0 \
-DENABLED_LOCAL_INFILE=1 \
-DMYSQL_UNIX_ADDR=/opt/mariadb/run/mysqld.sock \
-DDEFAULT_CHARSET=utf8mb4 \
-DDEFAULT_COLLATION=utf8mb4_general_ci \
-DWITH_SYSTEMD=yes

# 多线程编译（自动匹配CPU核心数，加速编译）
make -j$(nproc) && make install
```

## 安装

```bash
# 创建系统用户，归属mariadb组，禁止终端登录
useradd -g mariadb mariadb -s /sbin/nologin

# 批量创建所需目录
mkdir -p /opt/mariadb-data /opt/mariadb/run /opt/mariadb/log /opt/mariadb/etc

# 递归授权数据库运行目录
chown -R mariadb:mariadb /opt/mariadb-data /opt/mariadb/run /opt/mariadb/log /opt/mariadb/etc

# 严格权限配置（数据库目录最高安全级别）
chmod 700 /opt/mariadb-data # 存储的数据库在该目录
chmod 750 /opt/mariadb/run
chmod 750 /opt/mariadb/log
chmod 750 /opt/mariadb/etc
```

### 配置文件

```bash
cat > /opt/mariadb/etc/mariadb.cnf << 'EOF'

[mysqld]
basedir=/opt/mariadb
datadir=/opt/mariadb-data
socket=/opt/mariadb/run/mysqld.sock
pid-file=/opt/mariadb/run/mariadb.pid
port=3306
user=mariadb
log-error=/opt/mariadb/log/mariadb.err
innodb_buffer_pool_size=512M

[mysqld_safe]
log-error=/opt/mariadb/log/mariadb.err

[client]
socket=/opt/mariadb/run/mysqld.sock
port=3306

EOF

chown mariadb:mariadb /opt/mariadb/etc/mariadb.cnf
chmod 644 /opt/mariadb/etc/mariadb.cnf

```
### 初始化数据库
关键规则**：初始化命令的 datadir 必须与配置文件完全一致，否则启动报错

```bash
/opt/mariadb/scripts/mariadb-install-db \
--user=mariadb \
--datadir=/opt/mariadb-data \
--basedir=/opt/mariadb
```

### 配置systemd服务

```bash
cat > /usr/lib/systemd/system/mariadb.service << 'EOF'

[Unit]
Description=MariaDB 11.8.6 database server
Documentation=man:mariadbd(8)
Documentation=https://mariadb.com/kb/en/library/systemd/
After=network.target

[Install]
WantedBy=multi-user.target

[Service]
##############################################################################
## Core requirements
##
Type=notify
PrivateNetwork=false

User=mariadb
Group=mariadb
AmbientCapabilities=CAP_IPC_LOCK

ProtectSystem=full
ProtectHome=false
ReadWritePaths=/opt/mariadb /opt/mariadb-data

EnvironmentFile=
ExecStartPre=
ExecStart=/opt/mariadb/bin/mariadbd --defaults-file=/opt/mariadb/etc/mariadb.cnf 
ExecStartPost=

KillSignal=SIGTERM
SendSIGKILL=no
Restart=on-abnormal
RestartSec=5s
UMask=007
##############################################################################
## USERs can override
##
PrivateTmp=false
TimeoutStartSec=900
TimeoutStopSec=900
TasksMax=99%

LimitNOFILE=32768
LimitMEMLOCK=524288
EOF

# 重载systemd配置，识别修改后的服务文件
systemctl daemon-reload

# 校验服务配置是否生效
systemctl cat mariadb.service

# 开机自启 + 立即启动服务
systemctl enable --now mariadb

# 查看运行状态
systemctl status mariadb
```

### 初始化数据库
```bash
/opt/mariadb/bin/mariadb -S /opt/mariadb/run/mysqld.sock -u root
```

```mysql
ALTER USER 'root'@'localhost' IDENTIFIED BY '自定义强密码';
FLUSH PRIVILEGES;
EXIT;

# 创建radius专用数据库
CREATE DATABASE raddb DEFAULT CHARACTER SET utf8mb4;

# 创建数据库用户并授权
GRANT ALL ON raddb.* TO 'raduser'@'localhost' IDENTIFIED BY 'radpass';

# 刷新权限生效
FLUSH PRIVILEGES;
EXIT;
```
