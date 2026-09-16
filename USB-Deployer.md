# Linux USB 部署器

adb-deployer 适合将多台 USB 手机长期接入同一平台，也可在多台 Linux 主机上各运行一个部署器。默认 `host` 模式下，每台 Android 设备对应 Linux 上独立的 Agent 进程和身份。

## 1. 准备手机

开启开发者选项和 USB 调试，使用支持数据传输的线缆连接 Linux 主机，并在手机上允许该 ADB 主机密钥。

如果能投屏却不能点击，检查手机厂商的 USB 输入授权。例如部分小米系统另有「USB 调试（安全设置）」；选项名称和可用性随系统版本变化。

## 2. 创建常驻部署器凭据

管理员进入网页「部署 → 常驻部署器凭据」，输入便于识别主机的名称并创建凭据。默认无限期，也可以设置到期时间。原始凭据只显示一次。

部署器仅需此凭据，不需要服务器 JWT 密钥、管理员密码或数据库密码。

## 3. 创建独立 Compose

在 USB 主机的独立目录保存 `docker-compose.yml`：

~~~yaml
name: scrcpycat

services:
  adb-deployer:
    image: ${SCRCPYCAT_ADB_IMAGE:?set_an_adb_deployer_image}
    restart: unless-stopped
    env_file:
      - .env
    environment:
      SCRCPYCAT_DEPLOYMENT_TOKEN: ${SCRCPYCAT_DEPLOYMENT_TOKEN:?set_a_deployment_token}
      ADB_LIBUSB: ${SCRCPYCAT_ADB_LIBUSB:-0}
    network_mode: host
    command:
      - --mode=${SCRCPYCAT_ADB_MODE:-host}
      - --state-dir=/var/lib/scrcpycat/adb-deployer
      - --artifact-dir=/opt/scrcpycat/agent/bin
      - --scrcpy-jar=/opt/scrcpycat/scrcpy/scrcpy-server
      - --signaling=${SCRCPYCAT_AGENT_SIGNALING_URL:?set_an_agent_signaling_url}
      - --control-plane=${SCRCPYCAT_CONTROLPLANE_URL:?set_a_control_plane_url}
      - --force=${SCRCPYCAT_ADB_FORCE:-false}
    volumes:
      - /dev/bus/usb:/dev/bus/usb
      - ./adb-keys:/root/.android
      - ./adb-state:/var/lib/scrcpycat/adb-deployer
    device_cgroup_rules:
      - "c 189:* rmw"
    security_opt:
      - no-new-privileges:true
~~~

同目录保存 `.env`：

~~~dotenv
SCRCPYCAT_ADB_IMAGE=ghcr.io/cwithw/scrcpycat-adb-deployer:v0.0.4
SCRCPYCAT_DEPLOYMENT_TOKEN=scd.REPLACE_ID.REPLACE_SECRET
SCRCPYCAT_ADB_MODE=host
SCRCPYCAT_ADB_LIBUSB=0
SCRCPYCAT_ADB_FORCE=false
SCRCPYCAT_AGENT_SIGNALING_URL=wss://scrcpycat.example.com/register_agent
SCRCPYCAT_CONTROLPLANE_URL=https://scrcpycat.example.com
~~~

将控制面地址和部署凭据替换为实际值。由于使用 host 网络，此处填写主机可访问的地址，不使用 `controlplane` 之类的 Compose 内部 DNS 名称。

## 4. 启动与检查

~~~sh
docker compose --env-file ".env" config --quiet
docker compose --env-file ".env" pull adb-deployer
docker compose --env-file ".env" up -d adb-deployer
docker compose --env-file ".env" ps
docker compose --env-file ".env" logs --tail=100 adb-deployer
docker compose --env-file ".env" exec adb-deployer adb devices -l
~~~

手机应显示为 `device`，随后在网页设备矩阵中上线。`unauthorized` 表示需要在手机确认 USB 调试授权；`offline` 或持续重连应先检查线缆、供电和 ADB 争用。

只让一个 ADB Server 管理同一批 USB 设备。不要同时让宿主机、其他容器和网页 WebUSB 占用它们。`adb-keys` 与 `adb-state` 必须保留，重建容器时继续挂载原目录。

## host 与 device 的选择

- `host`：手机通过 USB 提供采集与操作能力，网络走 Linux。手机 Wi-Fi 关闭后仍可使用，但 USB/ADB 断开会结束对应会话。
- `device`：把 Agent 部署到 Android，网络走手机。手机必须能访问配置的信令地址。

修改 `SCRCPYCAT_ADB_MODE` 后重建部署器容器。CLI 的模式优先级是 `--mode` > `SCRCPYCAT_ADB_MODE` > `host`。

host 模式要求 Android 支持 ADB Shell v2；不支持时可选择 device 模式。部署器自动发现在线 USB 设备，不会自动接管网络 ADB 设备。

`SCRCPYCAT_ADB_FORCE` 默认关闭。升级或诊断 device 模式时，已健康运行的 Agent 可能被跳过；需要替换工件时才启用强制重新部署，并按维护窗口处理会话中断。

## 凭据与身份的关系

常驻部署凭据用于申请绑定设备 ID 的一次性 enrollment，该路径签发的 enrollment 最长有效 15 分钟。注册成功后，Agent 使用持久身份重连。

撤销部署凭据会阻止后续注册，并使其尚未使用的 enrollment 失效；不会撤销已经注册的 Agent 身份。轮换步骤见[运维与备份](Operations)。
