# 架构与环境要求

## 组件分工

| 组件 | 运行位置 | 职责 |
| --- | --- | --- |
| 控制面 | Linux 服务器 | 提供网页、登录认证、设备权限、信令、分享、任务与文件接口 |
| PostgreSQL | 控制面可访问的数据库服务 | 持久保存用户、设备身份、标签、设置、分享、任务和审计记录 |
| Redis | 控制面可访问的服务 | 实时通知；官方 Compose 同时启用 Redis AOF 持久化 |
| coturn | 可选的网络中继主机 | 提供 STUN/TURN，帮助 WebRTC 穿越 NAT 或转发实时媒体 |
| adb-deployer | 接有 Android USB 设备的 Linux 主机 | 发现设备、申请注册凭据并启动匹配版本的 Agent |
| Agent | Linux USB 主机或 Android 内 | 调用 Android 上的 scrcpy，执行采集、控制、终端、文件及任务 |

前端编译后嵌入 Go 控制面，网页与 API 由同一个服务提供。发布的控制面镜像还包含网页部署所需的 Android Agent 和 scrcpy 工件。

~~~mermaid
flowchart LR
    B[浏览器] -->|HTTPS 与 WSS| C[Linux 控制面]
    C --> P[(PostgreSQL)]
    C --> R[(Redis)]
    D[Linux USB 部署器] -->|HTTPS 申请注册| C
    D --> H[host Agent]
    H -->|ADB| A[Android 与 scrcpy]
    D -.->|部署 device Agent| A
    H -->|WSS 注册与信令| C
    A -.->|device 模式 WSS| C
~~~

## 两种 Agent 运行模式

| 比较项 | `host`，部署器默认 | `device` |
| --- | --- | --- |
| Agent 进程 | Linux，每台设备一个独立进程 | Android 内的独立进程 |
| 网络出口 | Linux 主机 | 手机自身网络 |
| Android 访问 | 通过 ADB，要求 Shell v2 | 在设备内直接执行 |
| 持续 USB 连接 | 需要 | 注册、启动后通常不需要 |
| 适用场景 | USB 设备集中接入、手机网络受限 | 需要拔掉 USB 后继续远程使用 |

`device` 模式若使用依赖 ADB reverse 的地址，拔线仍会断开。两种模式均由 Agent 主动连接控制面。

## 实时数据走哪条路

| 功能 | 数据路径 |
| --- | --- |
| WebRTC 投屏、音频和实时控制 | 浏览器 ↔ Agent；无法直连时经 TURN |
| WebSocket 投屏、音频和控制 | 浏览器 ↔ 控制面 ↔ Agent |
| 高频列表预览 | Agent → 控制面 WebSocket → 浏览器 |
| 待机静态缩略图 | Agent 上传至控制面；浏览器经认证的 HTTP(S) 接口下载 |
| 设备文件管理 | 浏览器 ↔ 控制面 WebSocket ↔ Agent |
| 批量文件与 APK 分发 | 浏览器上传至控制面文件库；Agent 按任务下载 |

WebRTC 的认证与协商仍需要控制面。直连媒体可以减少服务器带宽占用，但网页、信令、静态截图和文件分发仍会产生服务器流量。

## 环境准备

- **服务器与 USB 主机**：Linux、Docker Engine、Compose v2。官方镜像提供 `linux/amd64` 和 `linux/arm64`。
- **Android**：开启 USB 调试并授权接入主机；Agent 工件提供 `arm64-v8a`、`armeabi-v7a`、`x86_64`、`x86`。
- **浏览器**：推荐近期版本的 Chromium 浏览器。WebUSB 和 WebCodecs 需要相应浏览器能力；公网通过 HTTPS 访问。
- **音频**：Android 11 及以上；`playback` 应用内录要求 Android 13 及以上，并受应用录音策略限制。
- **手机摄像头**：Android 12 及以上，实际镜头和编码规格由设备决定。

规模规划主要看同时采集的设备数、码率、分辨率和中继流量。USB 主机还需要考虑供电、USB 控制器与集线器的稳定性。建议先用目标型号验证投屏、输入、音频和恢复连接，再扩展设备数量。

下一步：[服务端部署](Server-Deployment)。
