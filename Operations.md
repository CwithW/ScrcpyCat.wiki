# 运维与备份

## 版本与升级

正式版本提供 Linux amd64/arm64 包、Android 工件包、`SHA256SUMS` 及两类多架构镜像。生产环境固定版本标签，控制面与所有 adb-deployer 使用同一版本。

升级前备份状态，查看 Release 说明，并安排会话中断窗口。将各主机 `.env` 中的镜像标签改为目标版本。

控制面主机：

~~~sh
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" pull controlplane
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" up -d --no-build --no-deps controlplane
curl --fail "http://127.0.0.1:8443/healthz"
~~~

每台独立 USB 主机：

~~~sh
docker compose --env-file ".env" pull adb-deployer
docker compose --env-file ".env" up -d adb-deployer
docker compose --env-file ".env" logs --tail=100 adb-deployer
~~~

device 模式需确认 Android 内运行的 Agent 也已更新。健康 Agent 可能被部署器跳过，必要时在维护窗口使用强制重新部署；之后恢复 `SCRCPYCAT_ADB_FORCE=false`。

升级后检查页面版本、设备在线数量、标签与设置，选一台设备验证投屏、输入和文件访问。回退代码版本前确认数据库状态兼容；需要恢复备份时，让数据库、资产和身份恢复到同一时间点。

## 需要保留哪些数据

| 数据 | 官方部署中的位置 | 内容 |
| --- | --- | --- |
| PostgreSQL | `postgres-data` 卷 | 用户、设备身份、标签、设置、分享、任务、资产索引、审计 |
| Redis | `redis-data` 卷 | Redis 持久数据 |
| 上传资产与静态图 | `asset-data` 卷，容器内 `/var/lib/scrcpycat/assets` | 文件库内容、`snapshots/` 缩略图 |
| USB 主机密钥 | `adb-keys` 卷或独立目录 | Android 授权的 ADB 主机密钥 |
| host Agent 身份 | `adb-state` 卷或独立目录 | 每台设备的持久身份与部署状态 |
| device Agent 身份 | Android 中的身份文件；Root 模块为 `/data/adb/scrcpycat/` | Android Agent 重连身份 |
| 部署配置 | 各主机 `.env`、Compose 与代理配置 | 地址、版本与运行凭据 |
| 浏览器偏好 | 各浏览器 localStorage | 列表视图、预览开关、个人设备设置、按键映射等 |

主机的数据库备份不会包含浏览器本地偏好。重建容器时继续使用原持久卷；不要将删除持久卷作为升级步骤。

## 备份数据库

以下命令只导出数据库。完整备份还应在同一维护窗口保存上表中的资产、配置和身份。

~~~sh
SCRCPYCAT_BACKUP_DIR="./backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$SCRCPYCAT_BACKUP_DIR"
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" exec -T postgres pg_dump -U scrcpycat -d scrcpycat -Fc > "$SCRCPYCAT_BACKUP_DIR/postgres.dump"
docker compose --env-file "deploy/.env" -f "deploy/docker-compose.yml" exec -T postgres pg_restore --list < "$SCRCPYCAT_BACKUP_DIR/postgres.dump"
~~~

为了让数据库资产索引与文件内容一致，在维护窗口暂停控制面写入，再通过已有的卷备份或磁盘快照工具保存数据库与资产。对 Redis 和部署器状态也采用一致的停止/快照策略，备份完成后恢复服务。

在隔离环境验证备份可恢复，再将备份用于生产恢复。备份包含账号、设备身份和运行凭据，应使用受控存储。

## 静态缩略图会不会一直累积

`assets/snapshots/` 使用设备 ID 的 SHA-256 作为文件名，每台设备保留一张 PNG。正常更新原子覆盖原文件，并清理本次临时文件，因此不会按截图次数无限增加。

离线设备的最后一张图仍保留；目前没有按离线时间自动过期删除。设为 `-1` 只停止生成新图。设备 ID 数量持续增加时，保留图片数量也会随之增加。

如果需要检查用量，应查看 `asset-data` 实际挂载目录中的 `snapshots/`，不要将整个文件库大小当作截图大小。控制面是 distroless 镜像，应从宿主或只读挂载该卷的维护容器检查。

## 轮换部署器凭据

1. 在网页「部署 → 常驻部署器凭据」创建新凭据。
2. 更新相应 USB 主机 `.env` 中的 `SCRCPYCAT_DEPLOYMENT_TOKEN`。
3. 重建部署器容器，确认接入正常。
4. 在网页撤销旧凭据。

这只轮换注册入口凭据，已经注册的 Agent 继续使用其持久身份。JWT 密钥、数据库密码与 Agent 身份具有不同用途，不应混用。

## 常用配置

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `SCRCPYCAT_TASK_TTL` | `24h` | 任务可领取、执行的有效期 |
| `SCRCPYCAT_AUDIT_RETENTION` | `2160h` | 审计保留时间 |
| `SCRCPYCAT_MAX_ASSET_BYTES` | `2147483648` | 单次服务器文件上传上限 |
| `SCRCPYCAT_ADB_LIBUSB` | `0` | ADB Server 的 Linux USB 后端选择 |
| `SCRCPYCAT_ADB_MODE` | `host` | Agent 运行位置 |

完整变量见[配置样例](https://github.com/CwithW/ScrcpyCat/blob/v0.0.4/deploy/.env.example)。
