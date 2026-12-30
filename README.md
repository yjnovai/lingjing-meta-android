# 聆境 Meta · Android

官网与正式版发布仓库。聆境 Meta 是基于 mihomo 内核的 Android 代理客户端，通过 Android 系统 VPN 接管流量，使用导入的配置选择节点并执行分流规则。

## 官网

<https://yjnovai.github.io/lingjing-meta-android/>

## 下载安装

- 最新正式版：<https://github.com/yjnovai/lingjing-meta-android/releases/latest/download/lingjing-meta-android-arm64-v8a.apk>
- 全部版本：[Releases](https://github.com/yjnovai/lingjing-meta-android/releases)
- 当前版本：v1.0.15
- 系统要求：Android 8.0 及以上，arm64-v8a
- 安装包大小：约 24.6 MiB

**升级提醒**　v1.0.4 和调试版用户请先将订阅地址、配置文件保存到应用外，确认可以重新导入后再卸载旧版、安装新版。签名不同，无法直接覆盖安装。 v1.0.3、v1.0.6、v1.0.7、v1.0.8、v1.0.11、v1.0.12、v1.0.13 和 v1.0.14 正式版可直接覆盖升级。

## 功能

- **版本更新**：从 v1.0.8 起，发现新版会在后台下载安装包，切换应用也能继续。在「工具 → 关于聆境 Meta」可查看进度、手动检查或关闭启动检查。v1.0.11 增加官网备用查询入口，安装前校验文件大小和 SHA-256。安装时根据 Android 提示确认。
- **配置导入**：支持扫码、URL 订阅、Clash YAML 和远程节点集、Shadowrocket 分享链接与 Base64 订阅、从 .conf 导入 [Proxy] 节点、单节点 SOCKS5 手动填写，或从零开始创建；远程订阅可开启自动更新，也可生成二维码分享给可信设备。
- **代理与节点**：按策略组切换节点，支持标签页 / 列表视图、节点搜索、按延迟或名称排序、隐藏超时节点及延迟测速。
- **规则分流**：规则 / 全局 / 直连三种出站模式，连接中切换立即下发内核；覆写规则可一键屏蔽 QUIC、STUN，并将 Apple / Microsoft / 局域网放行直连。
- **实时仪表盘**：系统 VPN 状态、运行时长、上下行速度曲线与累计流量、出口 IP / 所属机构 / 网络类型、实时连接、最近请求、内网 IP 与内存信息；卡片可自由开关和排序。允许通知后，通知栏显示连接状态、出口地区图标和 IP。
- **系统 VPN 与 TUN**：基于 Android VpnService 接管 TCP / UDP / DNS，无需 Root；协议栈支持 System / gVisor / Mixed，MTU 1280–9000 可调。
- **工具与外观**：语言支持简体中文 / English；主题支持自动 / 浅色 / 深色、10 套主题色、4 种配色风格、纯黑模式、液态玻璃底栏与悬浮底栏。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| [docs/](docs/) | 官网页面（GitHub Pages，来源 `main` 分支 `/docs`） |
| [docs/latest.json](docs/latest.json) | 应用检查更新的备用版本信息，随正式版同步更新 |
| Releases | 正式版安装包与版本记录 |

## 反馈

问题反馈：<yjnova@126.com>

## 许可

聆境 Meta 基于 GPL-3.0 许可的 mihomo 内核构建；第三方代码和资源适用各自的许可。
