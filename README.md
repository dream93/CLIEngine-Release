# CE CLI 0.1.0-alpha.3 · Windows x64 与 macOS arm64 预发布版

CE 可以在本地校验场景、回放输入、构建资源并打包离线 HTML。本版新增 Windows 原生 CLI，支持从同一份纯色矩形场景生成 TikTok、快手、哔哩哔哩、小米小游戏及联盟快游戏工程。联盟目标需分别选择 OPPO 或 vivo。

## 安装与自检

阅读[本版安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.3/INSTALL.md)，或把这句话交给有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.3/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0-alpha.3，告诉我实际版本和可直接运行的绝对路径。

从[预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.3)下载匹配的 ZIP 和[本版 SHA256SUMS](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.3/SHA256SUMS)，并与安装说明核对。仓库根目录的校验单仅适用于 alpha.1。GitHub 自动生成的源码归档不含 CLI。

| 目标环境与下载 | 原生验证与限制 |
| --- | --- |
| [Windows 10/11 x64](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.3/ce-windows-x64-0.1.0-alpha.3.zip)，64 位 Windows PowerShell 5.1 | 仅在 Windows Server 2025 x64 用本地镜像验证安装与自检，未实测 Windows 10/11 桌面。程序未用 Authenticode 签名，依赖系统自带的 `msvcrt.dll` 等组件，无法保证跨系统版本兼容。 |
| [macOS 12 及以上版本的 Apple 芯片 Mac](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.3/ce-macos-arm64-0.1.0-alpha.3.zip)，原生 arm64 终端 | 在 macOS 27.3 arm64 验证安装与自检，未实测最低系统版本。使用 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。 |

摘要校验不能证明发布者身份。若校验失败或遇到 SmartScreen、Gatekeeper 或组织策略拦截，请停止并保留安全设置。安装按版本分目录，不修改 PATH。自检应报告引擎 `0.1.0-alpha.3` 和协议 `1`。回退时使用原版本的绝对路径。[alpha.2](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2) 和 [alpha.1](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1) 仍可下载。

## 使用范围

两端均验证了小游戏工程生成。交互在模拟宿主验证，官方运行、审核与真机表现请逐端验证。未测不同 CPU 上的纹理编码性能。本包不含平台 SDK 或厂商工具。只构建可信项目，含 `cargo` 资源的工程可能执行本机代码，需另备 Rust、Cargo、Wasm 目标、锁文件和离线依赖。

请保留各自 ZIP 内的 README、[CE 许可](LICENSE) 和 `THIRD_PARTY_NOTICES.txt`。Windows 包含额外的第三方声明。分发生成的页面或工程时，请保留适用的版权与许可，并另行核对素材授权。
