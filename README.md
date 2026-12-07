# DLManagerEnhance

适用于小米 HyperOS「下载管理」的 LSPosed 增强模块。Aria2 Next 版将 **aria2-next 3.1.3** 内嵌到系统下载服务，在保留原生界面和任务管理的前提下扩展下载能力，也可以切回迅雷下载引擎。

> [!IMPORTANT]
> 本版更换了签名密钥，无法从旧 AB 版直接覆盖升级：请先卸载旧版再安装，卸载前请备份需要保留的配置。

## 功能

- **下载协议**：HTTP(S) 分段并发下载、BitTorrent 种子、磁力链接（可导出种子）、HLS / DASH 媒体合成、SFTP、eD2k 和 Metalink 4。
- **下载控制**：断点续传、超时重试、全局与单任务的下载 / 上传限速、代理与 User-Agent 等网络设置。
- **媒体下载**：合成 MP4 / MKV，设置默认视频轨、音轨、字幕和直播录制时长。
- **界面增强**：「下载中」「已下载」双页、原生任务详情显示分段进度、隐藏热榜、第三方应用拉起下载的确认弹窗。
- **模块设置**：集成在下载管理原有设置中，分为通用、基础、连接、网络、速度限制、BitTorrent、媒体、文件分类；固定选项使用 Miuix 分段按钮直接切换。

## 使用

1. 安装模块 APK（`arm64-v8a`，内置 aria2-next 原生引擎）。
2. 在 LSPosed 中启用模块，作用域为「下载管理程序」及其界面（`com.android.providers.downloads` 与 `com.android.providers.downloads.ui`）。
3. 重启设备或停止上述两个宿主，打开「下载管理 → 设置 → 下载引擎选择」选择 **Aria2 Next**。

主要适配下载管理 `126.07.02.806006`；其他版本的兼容性可能不同。

## 源码与许可

- 源码仓库：<https://github.com/peacegm365/DLManagerEnhance>（镜像：[GitLab](https://gitlab.com/FengGuan/DLManagerEnhance)）
- 发布说明与更新日志见源码仓库的 [Releases](https://github.com/peacegm365/DLManagerEnhance/releases)。
- 项目许可见源码仓库 [LICENSE](https://github.com/peacegm365/DLManagerEnhance/blob/main/LICENSE)；内嵌的 aria2-next 代码遵循 GPL-2.0-or-later。