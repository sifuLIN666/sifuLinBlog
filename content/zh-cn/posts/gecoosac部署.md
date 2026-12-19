+++
title = 'Gecoosac部署'
date = 2026-12-19
draft = false
slug = 'gecoosac部署'
summary = '纯纯不想买ac'
tags = ["ac","集客固件"]
categories = []
series = []
math = false
toc = true
comments = true
+++
## 前言
家里有大house都知道, AC+AP的WIFI覆盖方式要比MESH组网效果更好一点, 但是像我这种没苦硬吃没有大house的硬买了个集客ap的人来说, 总要折腾一个ac吧

## 部署 
其实这个部署很简单, 只需要到[官网](https://wwo.lanzouu.com/imuFd38hb37a)下载一下包就好, 密码**"6pyp"**

```bash
useradd -r -s /usr/sbin/nologin gecoos
mkdir -p /opt/gecoos/{upload,pid,logs,bin,data.db}
chown -R gecoos:gecoos /opt/gecoos
chmod -R 750 /opt/gecoos

cat >> /usr/lib/systemd/system/gecoosac.service << EOF
[Unit]
Description=AC Linux Service
After=network.target
[Service]
Type=simple
User=gecoos
Group=gecoos
ExecStart=/opt/gecoosac/bin/ac_linux_amd64 -p 60650 -mp 8080 -f /opt/gecoosac/upload/ -dbpath /opt/gecoosac/ -passwd @w5028sr5026 -token 1 -lang zh -https 0 -piddir /opt/gecoosac/pid/ -isonlyoneprot 0
PIDFile=/opt/gecoosac/pid/ac_pid
Standardoutput=append:/opt/gecoosac/1ogs/ac_linux_amd64.log
StandardError=append:/opt/gecoosac/1ogs/ac_linux_amd64.log
StartLimitInterval=60
StartLimitBurst=5
KillSiqnal=SIGTERM
TimeoutStopSec=10
KillMode=mixed
[Install]
WantedBy=multi-user.target
EOF
```