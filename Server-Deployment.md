# Linux 服务端部署

本页使用官方 Release 和 GHCR 镜像，部署控制面、PostgreSQL 与 Redis。TURN 和 USB 部署器分别见[网络指南](TURN-and-Network)与[USB 指南](USB-Deployer)。

## 1. 下载发布包

以下为 `amd64` 示例；ARM64 主机将文件名与目录名中的 `amd64` 改为 `arm64`。

~~~sh
mkdir -p "scrcpycat-install"
cd "scrcpycat-install"
curl -fLO "https://github.com/CwithW/ScrcpyCat/releases/download/v0.0.4/scrcpycat-v0.0.4-linux-amd64.tar.gz"
curl -fLO "https://github.com/CwithW/ScrcpyCat/releases/download/v0.0.4/SHA256SUMS"
sha256sum --ignore-missing -c "SHA256SUMS"
tar -xzf "scrcpycat-v0.0.4-linux-amd64.tar.gz"
cd "scrcpycat-v0.0.4-linux-amd64"
cp "deploy/.env.example" "deploy/.env"
~~~

确认校验结果为 `OK` 后再解压、部署。Release 包内有 Linux 程序、Android 工件、Compose、配置样例与许可证。直接使用镜像时，宿主机无需安装 Go、Node.js 或 Android SDK。

## 2. 配置控制面

编辑 `deploy/.env`，替换域名及全部密码占位符：

~~~dotenv
SCRCPYCAT_PUBLIC_URL=https://scrcpycat.example.com
SCRCPYCAT_IMAGE=ghcr.io/cwithw/scrcpycat:v0.0.4
SCRCPYCAT_ADB_IMAGE=ghcr.io/cwithw/scrcpycat-adb-deployer:v0.0.4
SCRCPYCAT_JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
SCRCPYCAT_ADMIN_USERNAME=admin
SCRCPYCAT_ADMIN_PASSWORD=REPLACE_WITH_A_UNIQUE_ADMIN_PASSWORD
SCRCPYCAT_POSTGRES_PASSWORD=REPLACE_WITH_A_RANDOM_HEX_PASSWORD

SCRCPYCAT_HTTP_PORT=127.0.0.1:8080
SCRCPYCAT_CONTROLPLANE_PORT=127.0.0.1:8443
SCRCPYCAT_TRUSTED_PROXY_CIDRS=127.0.0.1/32,::1/128

SCRCPYCAT_AGENT_SIGNALING_URL=wss://scrcpycat.example.com/register_agent
SCRCPYCAT_CONTROLPLANE_URL=https://scrcpycat.example.com
~~~

`openssl rand -base64 48` 可生成 JWT 密钥；`openssl rand -hex 32` 可生成便于写入数据库连接串的密码。管理员密码、数据库密码和 TURN 密码分别设置。

`SCRCPYCAT_ADMIN_USERNAME` 与 `SCRCPYCAT_ADMIN_PASSWORD` 用于初始化管理员。账号创建后，在网页管理界面重置密码。

暂未配置 TURN 时，可以先使用可达的 STUN 服务，例如：

~~~dotenv
SCRCPYCAT_TURN_URLS=stun:stun.cloudflare.com:3478
SCRCPYCAT_TURN_USERNAME=unused
SCRCPYCAT_TURN_CREDENTIAL=unused
~~~

根据所在网络确认 STUN 地址可达，或替换为自有服务。Compose 要求用户名与凭据非空；STUN 不使用这两个字段。跨 NAT 直连不成功时，应补充 TURN，或使用 WebSocket 投屏。

## 3. 启动三个服务

在发布包根目录执行：

~~~sh
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" config --quiet
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" pull controlplane postgres redis
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" up -d --no-build controlplane postgres redis
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" ps
curl --fail "http://127.0.0.1:8443/healthz"
~~~

这里显式指定服务名，便于将 TURN、USB 接入部署在其他主机。数据库、Redis 和上传资产使用持久卷。

## 4. 配置 HTTPS 反向代理

**8080 和 8443 都映射到同一个明文 HTTP 控制面服务。端口号 8443 不代表启用了 TLS。** 公网由反向代理提供 HTTPS。

宿主机 Caddy 的最小站点配置：

~~~caddyfile
scrcpycat.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8443 {
        header_up Host {host}
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
}
~~~

域名解析到该主机，并满足 Caddy 证书签发的网络条件。Caddy 自动处理 WebSocket 升级。

使用 Nginx 或其他代理时，需同时转发网页、API、`/connect_client` 和 `/register_agent`，支持 WebSocket Upgrade，并为长连接设置合适的读取超时。

仅将实际反向代理的来源地址加入 `SCRCPYCAT_TRUSTED_PROXY_CIDRS`，且代理必须覆盖客户端传入的 `X-Forwarded-For`。容器网络中的代理或宿主机代理经过 Docker 转发后，控制面看到的来源可能是容器网关，应按实际拓扑填写。

## 5. 登录与接入设备

打开 `https://scrcpycat.example.com`，使用刚配置的管理员账号登录。随后进入「部署」，创建常驻部署器凭据，或通过网页部署 Android Agent。

常用排查命令：

~~~sh
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" logs --tail=100 controlplane postgres redis
~~~

控制面使用 distroless 非 root 镜像，容器内没有交互式 shell。日常诊断使用健康接口、容器日志和 Compose 状态。

下一步：[TURN 与网络](TURN-and-Network) · [Linux USB 部署器](USB-Deployer)。
