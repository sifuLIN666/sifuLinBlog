+++
title = 'Vaultwarden部署指南'
date = 2026-12-19
draft = false
slug = 'vaultwarden部署指南'
summary = '保护好自己的小咪咪'
tags = ["vaultwarden", "rust"]
categories = []
series = []
math = false
toc = true
comments = true
+++
## 前言
windows、ios、android各种密钥是不是烦的要死, 根本没法管理? 一些第三方的密码管理机构又信不过? 莫慌, bitwarden自部署项目来了, 大部分都是需要docker, 但是各位是知道我的, 非常不喜欢docker, 于是来一个自己编译的教程

先去[项目地址](https://github.com/dani-garcia/vaultwarden.git)下载源码后上传到编译服务器
## 编译
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh # 首先安装rust
apt install -y build-essential git pkg-config libssl-dev libsqlite3-dev # 安装sqlite依赖
cargo build --features sqlite --release # 进入vaultwarden源码进行编译sqlite版本, 需确保目录有Cargo.toml
mkdir -p /opt/vaultwarden/{bin,etc,var}
mkdir -p /opt/vaultwarden/var/lib

./vaultwarden hash
# 生成命令：./vaultwarden hash
# ADMIN_TOKEN='ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$I88OuL7Bbij9ZqSU+3t3Duh2RttK203iO1n/rFmnB4U$Eqi6o5LHdlrsukXzA4bf2HDDXdOso8erdRybee3JuYE'' 复制下来
```

来这里下载一波[web界面](https://github.com/dani-garcia/bw_web_builds/releases), 解压后将文件夹上传至目标服务器, 编译出来的vaultwarden也上传至目标服务器

## 部署

```bash

useradd -r -s /usr/sbin/nologin vaultwarden
mv vaultwarden /opt/vaultwarden/bin
mv web-vault /opt/vaultwarden/var/lib
chown -R vaultwarden:vaultwarden /opt/vaultwarden
chmod -R 750 /opt/vaultwarden
# 配置文件
cat >> /opt/vaultwarden/etc/vaultwarden.env << EOF
########################
# 基础路径
########################
DATA_FOLDER=/opt/vaultwarden/var/lib
WEB_VAULT_FOLDER=/opt/vaultwarden/var/lib/web-vault
WEB_VAULT_ENABLED=true
# TMP_FOLDER=/opt/vaultwarden/var/lib

########################
# 核心（最重要两项）
########################
DOMAIN=https://vault.sifuhub.top:10444
# 生成命令：./vaultwarden hash
ADMIN_TOKEN='ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$I88OuL7Bbij9ZqSU+3t3Duh2RttK203iO1n/rFmnB4U$Eqi6o5LHdlrsukXzA4bf2HDDXdOso8erdRybee3JuYE''

########################
# 网络 & 反向代理
########################
ROCKET_ADDRESS=0.0.0.0
ROCKET_PORT=8000
# 代理传递真实客户端IP
IP_HEADER=X-Real-IP
IP_HEADER_TRUSTED_PROXIES=local

########################
# 功能开关
########################
ENABLE_WEBSOCKET=true
SIGNUPS_ALLOWED=true
INVITATIONS_ALLOWED=true
SENDS_ALLOWED=true
EMERGENCY_ACCESS_ALLOWED=true

########################
# 安全 & 存储限制
########################
# 阻止内置http客户端访问内网IP，防止SSRF风险（公网必开）
HTTP_REQUEST_BLOCK_NON_GLOBAL_IPS=true
USER_ATTACHMENT_LIMIT=51200
USER_SEND_LIMIT=20480
TRASH_AUTO_DELETE_DAYS=30

########################
# 日志
########################
LOG_LEVEL=info
EXTENDED_LOGGING=true

########################
# 邮件（可选，需要找回密码/新设备通知/邮件2FA才开）
########################
# SMTP_HOST=smtp.xxx.com
# SMTP_FROM=no-reply@vw.yourdomain.com
# SMTP_FROM_NAME=Vaultwarden
# SMTP_USERNAME=no-reply@yourdomain.com
# SMTP_PASSWORD=你的smtp密码
# SMTP_SECURITY=starttls
# SMTP_PORT=587

########################
# 数据库（sqlite默认无需改动）
########################
# DATABASE_URL=sqlite://data/db.sqlite3
# ENABLE_DB_WAL=true

EOF

# 配置systemd服务
cat > /usr/lib/systemd/system/vaultwarden.service << EOF
[Unit]
Description=Bitwarden Server (Rust Edition)
Documentation=https://github.com/dani-garcia/vaultwarden
# If you use a database like mariadb,mysql or postgresql, 
# you have to add them like the following and uncomment them 
# by removing the `# ` before it. This makes sure that your 
# database server is started before vaultwarden ("After") and has 
# started successfully before starting vaultwarden ("Requires").

# Only sqlite
After=network.target

# MariaDB
# After=network.target mariadb.service
# Requires=mariadb.service

# Mysql
# After=network.target mysqld.service
# Requires=mysqld.service

# PostgreSQL
# After=network.target postgresql.service
# Requires=postgresql.service


[Service]
# The user/group vaultwarden is run under. the working directory (see below) should allow write and read access to this user/group
User=vaultwarden
Group=vaultwarden
# Use an environment file for configuration.
EnvironmentFile=/opt/vaultwarden/etc/vaultwarden.env
# The location of the compiled binary
ExecStart=/opt/vaultwarden/bin/vaultwarden
# Set reasonable connection and process limits
LimitNOFILE=1048576
LimitNPROC=64
# Isolate vaultwarden from the rest of the system
PrivateTmp=true
PrivateDevices=true
ProtectHome=true
ProtectSystem=strict
# Only allow writes to the following directory and set it to the working directory (user and password data are stored here)
WorkingDirectory=/opt/vaultwarden/var/lib
ReadWritePaths=/opt/vaultwarden/var/lib

[Install]
WantedBy=multi-user.target

EOF

systemctl daemon-reload
systemctl enable --now vaultwarden
```