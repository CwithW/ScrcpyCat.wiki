# 源码构建与开发

## 工具与源码结构

准备 Go 1.24+、Node.js 24、npm 和 Docker BuildKit。Android 工件使用容器中的 NDK/SDK 构建。第三方源码随仓库保存，无需初始化 Git submodule。

| 目录 | 内容 |
| --- | --- |
| `backend/` | Go 控制面、API、权限与持久化 |
| `frontend/web-app/` | Vue 前端 |
| `agent/` | host/device 共用的 Agent 实现 |
| `adb-deployer/` | Linux USB 自动部署器 |
| `third_party/scrcpy/` | 本项目使用的 scrcpy server 源码 |
| `third_party/gadb/` | 纯 Go ADB 客户端 |
| `deploy/` | Compose 与配置样例 |

## 构建组件

在仓库根目录执行：

~~~sh
make build-controlplane
make build-host-agent build-adb-deployer
make build-agent-docker build-scrcpy-server
~~~

`build-controlplane` 会先编译前端、生成许可证汇总，再嵌入 `bin/scrcpycat-controlplane`。host Agent 和部署器使用纯 Go 构建；Android Agent 使用 NDK 链接 Android 运行时。

Android Agent 输出在 `bin/agent/` 下的四个 ABI 目录，scrcpy server 输出在 `bin/scrcpy-server/`。构建 Docker 镜像前需要准备这些匹配的工件。

构建目标会把环境中的代理变量传给 Docker，也可通过 `DOCKER_PROXY_ARGS` 调整。不要把实际代理凭据写入仓库。

## 本地前后端联调

~~~sh
npm --prefix "frontend/web-app" ci
npm --prefix "frontend/web-app" run dev
~~~

Vite 默认将 API 和 WebSocket 代理到 `http://localhost:8443`，可用 `VITE_PROXY_TARGET` 修改目标。

另一个终端配置可访问的 `SCRCPYCAT_POSTGRES_DSN`、`SCRCPYCAT_REDIS_URL`、管理员初始化参数、JWT 密钥及可写的 `SCRCPYCAT_ASSET_DIR` 后运行：

~~~sh
go run "./backend/cmd/controlplane"
~~~

运行时需要 PostgreSQL 和 Redis；内存存储用于测试。官方 Compose 不向宿主公开数据库端口，仅调整网页时也可以让 Vite 代理已有控制面。尚未编译嵌入网页时，Go 首页返回 503，API 仍可单独开发。

## 检查与打包

~~~sh
go test -race ./...
make test-frontend
make build-frontend
docker compose --env-file "deploy/.env.example" -f "deploy/docker-compose.yml" --profile usb config --quiet
make release VERSION=0.1.0-dev REVISION="$(git rev-parse HEAD)"
~~~

`make release` 生成 Linux amd64、Linux arm64 和 Android 三种归档，以及 `SHA256SUMS`。对正式发布，应让源码提交、`VERSION` 和 `REVISION` 对应，并保留许可证与工件清单。

## GitHub Actions 与镜像

推送主分支会执行验证与镜像构建。推送符合版本格式的 `v*` 标签会生成 Release 工件并发布多架构镜像；正式版本同步更新 `latest`，预发布版本不更新 `latest`。

运行在服务器上的本地构建镜像，不会仅因创建 Git 标签自动切换版本。部署时仍需修改镜像引用并更新容器，见[运维指南](Operations)。

## 维护文档

文档单独保存在 `https://github.com/CwithW/ScrcpyCat.wiki.git`，不属于主代码仓库。在项目目录内克隆为 `ScrcpyCat.wiki/` 后，将 `/ScrcpyCat.wiki/` 写入主仓库的 `.git/info/exclude`，以本地规则排除整个目录。

进入 `ScrcpyCat.wiki/` 后，按独立 Git 仓库提交和推送，不将其添加为 submodule。正文链接使用 Wiki 页名；增删页面时同步 `_Sidebar.md` 与首页导航。

更新指南时同时核对前端入口、后端接口、Agent 行为及默认值。新增功能的说明应以实际能力为准，并标明设备或浏览器条件。
