+++
title = 'Dpanel部署指南'
date = 2026-12-19
draft = false
slug = 'dpanel部署指南'
summary = '换一种方式管理docker'
tags = ["dpanel", "docker"]
categories = []
series = []
math = false
toc = true
comments = true
+++

## 前言
家里喜欢群P的朋友都知道, 如果每一台设备都有一个docker, 那管理起来就很麻烦。现在虽然有portainer那样的面板, 但是下载本身需要依赖docker, 现在的docker源又非常不稳定, 可以说进入一种你首先需要一只鸡才能获得鸡蛋养鸡的奇怪循环, 于是我干脆直接换成dpanel, 支持二进制部署, 极致轻量

## 部署

```bash
# 创建系统用户 dpanel：无登录 shell、无 home 目录、加入系统用户组
useradd -r -s /usr/sbin/nologin dpanel

# 初始化目录结构
mkdir -p /opt/dpanel/bin /opt/dpanel/etc /opt/dpanel/var

cat > /opt/dpanel/etc/config.yaml <<'EOF'
app:
  name: ${APP_NAME-dpanel}
  version: ${APP_VERSION}
  env: ${APP_ENV-lite}
  family: ${APP_FAMILY-ce}
  server: ${APP_SERVER-http}
server:
  http:
    host: ${APP_SERVER_HOST-0.0.0.0}
    port: ${APP_SERVER_PORT-8807}
    socket: ${APP_SERVER_SOCKET}
  prof:
    host: 0.0.0.0
    port: 8087
log:
  default:
    driver: stack
    channels:
      - file
      - console
  file:
    driver: file
    path: ${STORAGE_LOCAL_PATH}/logs/dpanel.log
    level: warn
  console:
    driver: console
    level: debug
database:
  default:
    driver: sqlite
    user_name: ${DB_USERNAME-root}
    password: ${DB_PASSWORD-123456}
    db_name: ${STORAGE_LOCAL_PATH}/dpanel.db
    charset: utf8mb4
    prefix: ims_
    options:
      mode: ${DP_DB_MODE}
system:
  baseurl: ${DP_SYSTEM_BASEURL}
  storage:
    local:
      path: ${STORAGE_LOCAL_PATH}
  permission:
    default_username: __public__
  docker:
    timeout: ${DP_SYSTEM_DOCKER_TIMEOUT-10}
EOF

# 配置文件归属与权限：root 拥有，dpanel 只读

chown -R dpanel:dpanel /opt/dpanel
chmod -R 750 /opt/dpanel
chmod 640 /opt/dpanel/etc/config.yaml
```

### 配置文件说明
1. **`${VAR-默认值}` 是环境变量占位写法**：外部传入了就用传入值，没传就用 `-` 后面的默认值。保持原样即可，实际值由 systemd 注入，便于后续改端口/改路径而不用动 yaml。
2. **`STORAGE_LOCAL_PATH`**：数据根目录，sqlite 库与日志都在这里自动拼接生成，必须指向 `/opt/dpanel/var`。
3. **`APP_SERVER_PORT`**：Web 端口，默认 8806/8086，这里统一覆盖为 `8807`。
4. **`APP_SERVER_SOCKET`**：unix socket 监听，走 HTTP 网页访问时**留空**。
5. **CORS**：直连 `IP:8807` 访问与后端同源，**不需要配置 CORS**；只有上了 Nginx 反向代理 / 域名访问时才需要追加来源地址，并填写 `system.baseurl`。
6. **`database` 里的 `user_name` / `password`**：sqlite 驱动的模板遗留项，**实际不生效**，无需修改（更不需要改成真实密码）。
7. **`system.docker.timeout`**：连接远程 Docker API 的超时秒数，同机房内网 10 够用，跨网段/弱网可调为 15~20。

### 生成systemd服务

```bash
cat > /usr/lib/systemd/system/dpanel.service <<'EOF'
[Unit]
Description=DPanel Lite Binary (Remote Docker Manager)
After=network-online.target
Wants=network-online.target
Documentation=https://dpanel.cc/

[Service]
Type=simple
User=dpanel
Group=dpanel

# 工作目录与数据目录
WorkingDirectory=/opt/dpanel/var
Environment="STORAGE_LOCAL_PATH=/opt/dpanel/var"
Environment="APP_SERVER_HOST=0.0.0.0"
Environment="APP_SERVER_PORT=8807"
Environment="DP_SYSTEM_DOCKER_TIMEOUT=10"

ExecStart=/opt/dpanel/bin/dpanel server:start -f /opt/dpanel/etc/config.yaml

Restart=on-failure
RestartSec=5s
TimeoutStopSec=20

# 日志走 journald
StandardOutput=journal
StandardError=journal

# 安全加固
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true
ReadWritePaths=/opt/dpanel/var

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now dpanel

# 查看状态
systemctl status dpanel

# 实时日志
journalctl -u dpanel -f
```

## 初始化
1. 浏览器打开 `http://<服务器IP>:8807`
2. 首次进入设置管理员账号 / 密码
3. 进入「系统 → 多服务端管理 → 添加服务端」
   - **SSH 方式（推荐）**：填远程 docker 主机的 SSH 账号（该账号需在 `docker` 组内或有 sock 访问权限），自动经 SSH 转发 `/var/run/docker.sock`，**无需开放 2375 端口**
   - **API 方式**：`tcp://<远端IP>:2376`，上传 CA / cert / key 证书

> ⚠️ 安全提醒：`tcp://0.0.0.0:2375` 为明文无认证接口，等于把宿主机 root 权限交出去，**禁止暴露公网**，内网也应尽量改用 SSH 方式或 TLS 2376。

### 远程主机配置
```json
{
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2376"],
  "tls": true,
  "tlsverify": true,
  "tlscacert": "/etc/docker/certs/ca.pem",
  "tlscert": "/etc/docker/certs/server-cert.pem",
  "tlskey": "/etc/docker/certs/server-key.pem"
}
```
```bash
systemctl restart docker
# 防火墙仅放行面板所在主机 IP
```

## 注意事项
1. 本机无需安装 Docker**：二进制版不依赖本地 dockerd，只需面板自身进程。即使装了 docker 也不冲突，不连本地 sock 就不受影响。

2. **compose 功能需要客户端**：若要在面板里用 compose 编排部署，需在本机安装 docker CLI 与 compose 插件（**只装客户端，不启用 dockerd**）：

   ```bash
   apt install docker-ce-cli docker-compose-plugin containerd.io
   ```

   在 systemd 加 `Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"`
   只看容器/日志/exec，不跑 compose，可以不装。

3. **权限问题**：进程是 `dpanel` 用户，`/opt/dpanel/var` 必须可写（第七步已 chown）。若做过安全加固后启动失败查看 journalctl 报错。

4. **yaml 缩进**：必须空格缩进，不能用 Tab。

5. **端口占用**：`8807` 若被占用，改 systemd 里 `APP_SERVER_PORT` 即可，无需改 yaml；另 `8087` 是 pprof 调试端口，不需要可自行在 yaml 关掉或不放行防火墙。

6. **反向代理场景**：部署到域名后面时，要在 yaml 里补 `cors` 白名单（填浏览器地址栏的完整域名，协议不能错，末尾不带 `/`），并把 `system.baseurl` 设为该域名。

7. **系统升级会清空系统目录**：若机器有"系统分区重置"类 OTA 行为，把 `/opt/dpanel/var` 移到持久化存储并把 `opt/dpanel/var` 做成软链，同时更新 `STORAGE_LOCAL_PATH` 与 `ReadWritePaths`。
