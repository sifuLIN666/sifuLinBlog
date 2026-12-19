+++
title = 'Bind编译指南'
date = 2026-12-19
draft = false
slug = 'bind编译指南'
summary = 'Article Description'
tags = ["DNS","bind9","递归DNS","singbox","科学上网"]
categories = ["bind9教程"]
series = ["DNS从入门到223.5.5.5"]
math = false
toc = true
comments = true
+++

## 前言
经过前两期的折腾, 想必大家对bind已经非常熟悉了, 我在这里贴个指路明灯, [指南1](https://vercel-blog.sifulin.top/zh-cn/2024/10/08/%E9%80%92%E5%BD%92%E6%9C%8D%E5%8A%A1%E5%99%A8bind9/),[指南2](https://vercel-blog.sifulin.top/zh-cn/2025/01/13/bind-singbox/), 今天主要来讲讲bind怎么编译, 这样方便迁移

## 编译
### 1. 安装编译依赖

```bash
apt update
apt install -y build-essential pkg-config libssl-dev libuv1-dev liburcu-dev libcap-dev
```

### 2. 下载源码

```bash
mkdir -p ~/src && cd ~/src
wget https://downloads.isc.org/isc/bind9/9.20.30/bind-9.20.30.tar.xz
tar -Jxf bind-9.20.30.tar.xz
cd bind-9.20.30
```

### 3. Configure（9.20 已废弃 `--enable-rpz/--enable-ipv6/--enable-threads`，默认开启）

```bash
./configure \
--prefix=/opt/bind \
--sysconfdir=/opt/bind/etc \
--localstatedir=/opt/bind/var \
--disable-chroot \
--disable-doh
```

> - DNSSEC 不在编译开关，在 named.conf 的 `dnssec-validation` 控制
> - 关闭 chroot：简化 VyOS 部署
> - 关闭 DoH：内网场景不需要

### 4. 编译 & 安装

```bash
make -j$(nproc) && make install
```

### 5. 提前在编译机生成 rndc 密钥（避免目标机缺库跑不了）

```bash
/opt/bind/sbin/rndc-confgen > /opt/bind/rndc.conf
head -n5 /opt/bind/rndc.conf | tail -n4 > /opt/bind/rndc.key
```
## 安装

### 需复制的目录
| 目录                | 是否迁移 | 说明                                     |
| ------------------- | -------- | ---------------------------------------- |
| `/opt/bind/bin`     | ✅ 迁移   | dig、nslookup、nsupdate 工具             |
| `/opt/bind/sbin`    | ✅ 迁移   | 核心 `named`、rndc 主程序                |
| `/opt/bind/lib`     | ✅ 迁移   | BIND 自带动态库（libisc、libdns 等）     |
| `/opt/bind/share`   | ❌ 没必要   | man 手册、zone 模板（可选但建议）        |
| `/opt/bind/include` | ❌ 不迁移 | C 头文件，仅编译用，运行不需要           |
| `/opt/bind/etc`     | ✅ 迁移   | named.conf、rndc.key、rpz.db、root.hints |
| `/opt/bind/var`     | ✅ 迁移   | 缓存、动态 zone（可目标机新建）          |

### 打包命令
```bash
cd /opt
tar -zcvf bind-transfer.tar.gz \
bind/bin \
bind/sbin \
bind/lib \
bind/rndc.key
```

上传至目标机器后

```bash
# 解压
cd /opt && tar -zxvf bind-transfer.tar.gz
```

### 运行环境准备

```bash
useradd -r -s /usr/sbin/nologin named
mkdir -p /opt/bind/etc /opt/bind/var
wget https://www.internic.net/domain/named.root -O /opt/bind/etc/root.hints
chown named:named /opt/bind
chmod 644 /opt/bind/etc/root.hints
```
**systemd服务配置**

```bash
cat >> /usr/lib/systemd/system/named.service << EOF
[Unit]
Description=ISC BIND 9 DNS
After=network.target

[Service]
Type=simple
User=named
Group=named
Environment="LD_LIBRARY_PATH=/opt/bind/lib64:/opt/bind/lib"
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ExecStart=/opt/bind/sbin/named -u named -c /opt/bind/etc/named.conf -f
ExecReload=/opt/bind/sbin/rndc reload
ExecStop=/opt/bind/sbin/rndc stop
Restart=on-failure

[Install]
WantedBy=multi-user.target

EOF

systemctl daemon-reload
systemctl enable --now named
systemctl status named
```
> - `After=network-online.target`：等路由/外网连通再启动，避免递归初始化拉根 DNSKEY 超时
> - `LD_LIBRARY_PATH`：解决 BIND 自带库路径；`extra-lib` 段是跨版本捞的 so

### 完整 named.conf（多 View + RPZ + 递归）


文件：`/opt/bind/etc/named.conf`

```named
include "/opt/bind/etc/named.conf.key";

options {
	directory "/opt/bind/var";
	dnssec-validation auto;
	listen-on port 53 { any; };
	listen-on-v6 port 53 { any; };
	allow-query { any; };
	recursion yes;
	allow-recursion { any; };
	recursive-clients 1024;
	managed-keys-directory "/opt/bind/var/cache";
};

zone "." {
	type hint;
	file "/opt/bind/etc/root.hints";
};

zone "rpz.local" {
	type master;
	file "/opt/bind/etc/rpz.db";
};

acl local-net { 127.0.0.1; ::1; };
acl vlan30 { 192.168.30.0/24; };
acl vlan20 { 192.168.20.0/24; };
acl default-lan { any; };

view localhost_view {
	match-clients { local-net; };
	recursion yes;
};

view vlan30_view {
	match-clients { vlan30; };
	recursion yes;
	response-policy { zone "rpz.local"; };
};

view vlan20_view {
	match-clients { vlan20; };
	recursion yes;
};

view default_view {
	match-clients { default-lan; };
	recursion yes;
    zone "sifuhub.top" {
		type master;
		file "/opt/bind/etc/db.sifuhub.top";
	};
    zone "." {
		type hint;
		file "/opt/bind/etc/root.hints";
	};
};
```

> **要点：**
>
> - 本机 127.0.0.1 必须能命中某个 view，否则本地 dig @127.0.0.1 直接 `REFUSED`
> - view 从上往下匹配，先命中的生效，后面的不再判断 → localhost 视图放最上面
> - 所有 view 都不写 `forwarders` = 原生递归（你要的模式）, 但一定要有hint文件
> - 要转发则各 view 内单独写 `forwarders { ... };`，会覆盖全局 options

### rpz.db（/opt/bind/etc/rpz.db）

```
$ORIGIN rpz.local.
$TTL 60
; 格式：域名 CNAME 目标IP.rpz-ip
example.com     CNAME 192.168.50.2.rpz-ip.
```

---

### root.hints 根提示文件

> BIND 自带（编译包默认不带 hint 文件）。源码里有 `doc/named.root`；也可在线下载官方最新版。

```bash
# 在线下载官方最新（推荐）
wget https://www.internic.net/domain/named.root -O /opt/bind/etc/root.hints

# 或 dig 现场生成
dig @a.root-servers.net . ns > /opt/bind/etc/root.hints
```

- 用途：递归 DNS 用来找 13 台全球根服务器
- **纯 forward 转发模式不需要**它；原生递归才用得到
- 已在上面 named.conf 中声明 hint zone

### 重新确认权限

```bash
# 用户
useradd -r -s /usr/sbin/nologin named

# 权限
chown -R named:named /opt/bind
chmod 750 /opt/bind
```