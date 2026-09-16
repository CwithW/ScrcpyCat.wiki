# ScrcpyCat 使用指南

ScrcpyCat 是自托管的 Android 远程设备管理平台。使用浏览器即可投屏、控制设备、访问终端和文件，并管理设备标签、用户权限及分享链接。

本文档按 **v0.0.4** 的实现编写，服务端与 USB 接入主机使用 Linux。文档组织参考[上游指南](https://webrtc-phone.com/docs/)，部署命令、功能说明和数据路径以 ScrcpyCat 为准。

## 第一次部署

1. 阅读[架构与环境要求](Architecture)，确定控制面、USB 主机与 TURN 的位置。
2. 按[服务端部署](Server-Deployment)启动控制面、PostgreSQL 和 Redis，配置 HTTPS。
3. 跨网络控制时，按[TURN 与网络](TURN-and-Network)配置中继。
4. 在[Linux USB 部署器](USB-Deployer)与[Android Agent 接入](Android-Agent)中选择接入方式。
5. 登录设备矩阵，找到在线设备，点击「控制」。

下载：[正式版本](https://github.com/CwithW/ScrcpyCat/releases/tag/v0.0.4) · [全部 Releases](https://github.com/CwithW/ScrcpyCat/releases)

镜像：`ghcr.io/cwithw/scrcpycat:v0.0.4`、`ghcr.io/cwithw/scrcpycat-adb-deployer:v0.0.4`。控制面和全部部署器应使用相同版本。

## 使用手册

| 要做的事 | 对应指南 |
| --- | --- |
| 查看设备、管理标签、切换列表与预览 | [设备矩阵、标签与预览](Device-Matrix) |
| 触控、输入中文、使用音频与手机摄像头 | [远程控制与音视频](Remote-Control) |
| 调整画质、设备唤醒、截图间隔，恢复全局继承 | [连接设置与继承](Connection-Settings) |
| 查看所有在线设备的性能趋势 | [监控大盘](Monitoring) |
| 分配设备、限制操作、创建分享与卡密 | [用户、权限与分享](Users-and-Sharing) |
| 管理 Android 文件、使用终端、批量安装应用 | [文件、终端与批量任务](Files-and-Tasks) |
| 升级、备份、轮换凭据 | [运维与备份](Operations) |
| 编译程序与镜像、修改前端 | [源码构建与开发](Development) |
| 排查设备离线、黑屏、没有声音或设置未生效 | [故障排查](Troubleshooting) |

## 首次使用时的默认行为

| 项目 | 默认值 |
| --- | --- |
| 设备展示方式 | 高密列表 |
| 高频实时预览 | 关闭，开关保存在当前浏览器 |
| 连接时保持设备唤醒 | 开启 |
| 预览时保持设备唤醒 | 关闭 |
| 显示连接状态栏 | 关闭 |
| 待机静态缩略图 | 每 10 秒更新；实时采集期间暂停定时截图 |

已有浏览器偏好和已保存的设备设置会继续生效。三个预览、唤醒开关的入口见[设备矩阵](Device-Matrix)和[连接设置](Connection-Settings)。

## 项目入口

- [源代码与界面截图](https://github.com/CwithW/ScrcpyCat)
- [问题反馈](https://github.com/CwithW/ScrcpyCat/issues)
- [配置样例](https://github.com/CwithW/ScrcpyCat/blob/v0.0.4/deploy/.env.example)
- [Wiki 与编辑历史](https://github.com/CwithW/ScrcpyCat/wiki)
