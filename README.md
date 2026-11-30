# 下载管理增强 / DLManagerEnhance

适用于小米 / HyperOS 下载管理（`com.android.providers.downloads`）的 LSPosed 模块。

## 功能

- **下载引擎替换**：迅雷下载引擎底层替换为 [AB Download Manager](https://github.com/AMVangelis/AB-DownloadManager) 引擎，真正的多线程分段下载（RangedParts），支持暂停续传。
- **多线程分段进度条**：下载详情页显示每个线程的分段与实时进度。
- **新建下载弹窗**：第三方应用拉起下载时弹出可编辑文件名的小确认框，自定义文件名直接落盘生效。
- **界面增强**：替换底栏 / 页签图标、隐藏迅雷标识、列表显示真实文件名而非随机名。

## 使用

1. 安装本模块 APK。
2. 在 LSPosed 中启用模块，作用域为「下载管理程序」及其界面（`com.android.providers.downloads` 与 `com.android.providers.downloads.ui`）。
3. 重启下载管理程序。

源码仓库：https://github.com/peacegm365/DLManagerEnhance

## 许可

MIT（详见源码仓库 LICENSE）。内嵌的 AB Download Manager 引擎代码遵循其原始许可证。