# TURN 与网络

## 选择连接方式

| 方式 | 适用条件 | 实时媒体经过哪里 |
| --- | --- | --- |
| WebRTC 自动 | 浏览器与 Agent 可直连，或配置了可用 TURN | 优先直连；必要时由 TURN 中继 |
| WebRTC 强制直连 | 已确认双方网络能够直达 | 浏览器与 Agent |
| WebRTC 强制中转 | 需要固定走中继路径 | TURN |
| WebSocket 投屏 | HTTPS/WSS 可用，但 WebRTC 路径不可达 | 控制面 |

连接设置中的「连接通道偏好」和「IP 协议偏好」作用于 WebRTC。强制 IPv4、IPv6 或直连会减少可用候选，排错时先恢复自动。

~~~mermaid
flowchart LR
    B[浏览器] <-->|WSS 信令| C[控制面]
    C <-->|WSS 信令| A[Agent]
    B <-->|WebRTC 直连| A
    B <-->|WebRTC 中继| T[coturn]
    T <-->|WebRTC 中继| A
~~~

host 模式的 Agent 使用 Linux 网络；device 模式使用 Android 网络。检查防火墙和 NAT 时，以 Agent 所在位置为准。

## 使用 Compose 部署 coturn

控制面镜像不内置 coturn。若与控制面同机，修改 `deploy/.env`：

~~~dotenv
SCRCPYCAT_TURN_REALM=scrcpycat.example.com
SCRCPYCAT_TURN_PUBLIC_IP=YOUR_PUBLIC_IP
SCRCPYCAT_TURN_RELAY_IP=0.0.0.0
SCRCPYCAT_TURN_USERNAME=scrcpycat
SCRCPYCAT_TURN_CREDENTIAL=REPLACE_WITH_A_UNIQUE_TURN_PASSWORD
SCRCPYCAT_TURN_MIN_PORT=50000
SCRCPYCAT_TURN_MAX_PORT=50100
SCRCPYCAT_TURN_URLS=turn:turn.example.com:3478?transport=udp,turn:turn.example.com:3478?transport=tcp
~~~

将域名与公网 IP 替换为真实的可达地址。TURN 主机经过 NAT 时，`SCRCPYCAT_TURN_PUBLIC_IP` 可使用 coturn 的 `公网IP/内网IP` 映射形式，`SCRCPYCAT_TURN_RELAY_IP` 填实际 relay 绑定地址。

~~~sh
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" pull coturn
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" up -d --no-build coturn
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" up -d --no-build --no-deps controlplane
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" logs --tail=100 coturn
~~~

coturn 使用 host 网络。仓库示例使用 TURN UDP/TCP；若配置 `turns:`，还需在自己的 coturn 配置中启用 TLS 并提供证书。

## 将 coturn 放在独立 Linux 主机

可以使用系统服务或独立容器。以 Debian/Ubuntu 的 coturn 软件包为例：

~~~sh
sudo apt-get update
sudo apt-get install -y coturn
~~~

在 `/etc/turnserver.conf` 设置：

~~~ini
listening-port=3478
fingerprint
lt-cred-mech
realm=scrcpycat.example.com
user=scrcpycat:REPLACE_WITH_A_UNIQUE_TURN_PASSWORD
external-ip=YOUR_PUBLIC_IP
min-port=50000
max-port=50100
no-cli
no-tls
no-dtls
no-multicast-peers
no-loopback-peers
~~~

多网卡主机按需设置 `listening-ip` 与 `relay-ip`；NAT 后的主机按 coturn 要求填写 `external-ip=公网IP/内网IP`。

~~~sh
sudo systemctl enable --now coturn
sudo systemctl status coturn --no-pager
~~~

在控制面的 `.env` 中填入此 TURN 的 URL、用户名和密码，然后重建控制面容器。系统服务与 Compose 方式二选一，避免监听端口冲突。

## 网络放行清单

| 位置 | 端口或流量 | 用途 |
| --- | --- | --- |
| HTTPS 反向代理 | TCP 443；证书方案需要时开放 TCP 80 | 网页、API 和 WSS |
| 控制面宿主 | 绑定 loopback 的 8080/8443 | 供本机代理访问 |
| TURN 主机 | TCP/UDP 3478 | TURN/STUN 监听 |
| TURN 主机 | UDP 50000–50100，或自定义范围 | relay 分配端口 |
| Agent 网络 | 到控制面的 HTTPS/WSS、到 STUN/TURN 的流量 | 注册、任务与连接 |
| WebRTC 双方 | ICE 协商使用的可达地址与 UDP 路径 | 直连媒体 |

服务器安全组、宿主机防火墙与 NAT 映射需要一致。网页能打开只证明 HTTPS 可用，不能证明 TURN relay 或 WebRTC 直连已通。

## 带宽与验证

先尝试默认自动连接，再开启「显示连接状态栏」观察连接质量；需要进一步确认路径时，可查看浏览器的 WebRTC 诊断信息。测试 TURN 时临时选择「强制中转」，成功后按需求恢复。

WebSocket 投屏的固定码率，以及 TURN 中继下的各路实际码率，都会消耗相应服务器带宽。弱网先降低长边分辨率与帧率，再调整码率或 BWE 范围。高频预览和文件分发也要计入带宽预算。
