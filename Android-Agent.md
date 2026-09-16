# Android Agent 接入

本页的方式都在 Android 内启动独立 Agent。注册后使用设备自身网络；若想让手机网络流量走 Linux USB 主机，使用[host 部署器](USB-Deployer)。

## 通用准备

1. 手机开启开发者选项、USB 调试并完成主机授权。
2. 确认手机能够访问 `wss://scrcpycat.example.com/register_agent`。
3. 管理员登录控制台，进入「部署」。
4. 为手机选择唯一设备 ID，例如 `phone-01`。ID 允许 1–32 位字母、数字、点、下划线和连字符。

部署包与注册令牌绑定设备 ID，不要把同一份首次注册配置分发给多台设备。

## 方式一：网页 WebUSB

适合手机连接在当前 Linux 浏览器主机上的场景。

1. 通过 HTTPS 或 localhost 打开控制台，使用支持 WebUSB 的浏览器。
2. 在「网页一键 USB 部署」中填写设备 ID 和信令地址。
3. 点击「连接 USB 设备并部署」，在浏览器选择手机，并在手机确认调试授权。
4. 等待工件推送、Agent 启动和健康检查结束。
5. 返回设备矩阵，确认设备在线，再开始控制。

此方式要求物理 USB 连接及 Linux 用户对 USB 接口的访问权限。若设备已被系统 ADB Server 或常驻部署器占用，先释放该占用，再交给 WebUSB。网络 ADB 设备不出现在 WebUSB 的选择器中。

## 方式二：Linux ADB 脚本包

适合已经安装 ADB 的 Linux 主机。

1. 在「部署 → 独立部署与配置指导」选择 ADB 一键部署包。
2. 下载并解压 `scrcpycat-adb.zip`。包内包含四种 Android ABI、scrcpy server 和本次注册配置。
3. 在解压目录检查连接并运行脚本：

~~~sh
adb devices -l
sh "./run.sh" --serial "YOUR_DEVICE_SERIAL"
~~~

脚本根据设备 ABI 推送正确的工件，并运行健康检查。多台设备同时连接时显式指定序列号。已通过 ADB 配对并连接的网络设备，也可以作为脚本目标；ADB 连接过程由操作者自行完成。

设备启动并上线后，可以拔掉 USB 验证其独立网络连接。手机重启会结束这种临时启动的进程，需要再次启动或使用下方开机自启方案。

## 方式三：已有 Root 环境的开机自启模块

适合已经安装 Magisk、KernelSU 或兼容模块管理器的设备。

1. 在部署页生成 Magisk 模块包 `scrcpycat-magisk.zip`。
2. 在模块管理器中从本地安装此包，并重启手机。
3. 等待 Android 启动完成和网络就绪，检查设备是否上线。
4. 在设备的 root shell 中使用以下命令诊断：

~~~sh
scrcpycatctl status
scrcpycatctl log
scrcpycatctl restart
~~~

模块将身份、PID 和日志保存在 `/data/adb/scrcpycat/`；守护脚本在 Agent 退出后尝试重新启动。升级模块时保留设备身份，避免把升级误做成全新注册。

## 令牌有效期与持续身份

| 来源 | 首次注册有效期 | 注册后 |
| --- | --- | --- |
| 网页 WebUSB | 15 分钟 | 使用设备持久身份重连 |
| 常驻部署器申请 | 最长 15 分钟 | 使用该设备的持久身份重连 |
| 管理员生成的 ADB / Magisk 包 | 24 小时 | 使用设备持久身份重连 |

下载包内含首次注册凭据，按部署凭据保管。超过首次注册期限且尚未成功注册时，重新生成包；正常已注册设备不需要定期重新下载部署包。

## 排查 Agent 启动

ADB 脚本和 WebUSB 部署的诊断入口：

~~~sh
adb -s "YOUR_DEVICE_SERIAL" shell "/data/local/tmp/scrcpycat-agent" --health
adb -s "YOUR_DEVICE_SERIAL" shell tail -n 80 "/data/local/tmp/scrcpycat-agent.log"
~~~

检查工件 ABI、系统时间、手机网络、TLS 证书和注册令牌有效期。健康检查说明本机进程状态，网页是否在线还取决于 Agent 到控制面的连接。
