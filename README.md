# CE CLI 0.1.0-alpha.4 · Windows x64 与 macOS arm64 预发布版

本版新增 `ce init`、`ce dev` 和 `ce report`。可以从空目录创建一个可点击的灯塔场景，边改颜色边预览，再检查构建产物和预算。

## 安装与自检

阅读[本版安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.4/INSTALL.md)，或把下面这句话交给有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.4/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0-alpha.4，告诉我实际版本和可直接运行的绝对路径。

从[预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.4)下载本机 ZIP 和[同版 SHA256SUMS](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.4/SHA256SUMS)，按安装说明核对摘要。仓库根目录的校验单只适用于 alpha.1。GitHub 自动生成的源码归档不含 CLI。

| 目标环境与下载 | 已测范围与限制 |
| --- | --- |
| [Windows 10/11 x64](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.4/ce-windows-x64-0.1.0-alpha.4.zip)，原生 64 位 Windows PowerShell 5.1 | 仅在托管的 Windows Server 2025 x64 上用本地镜像验证安装和自检，未实测 Windows 10/11 桌面。程序未用 Authenticode 签名，依赖系统自带的 `msvcrt.dll` 等组件，跨版本兼容性有限。 |
| [macOS 12 及以上的 Apple 芯片 Mac](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.4/ce-macos-arm64-0.1.0-alpha.4.zip)，原生 arm64 终端 | 在 macOS 27.3 arm64 验证安装和自检，未实测最低系统版本。使用 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。 |

摘要和临时签名不能证明发布者身份。校验失败或遇到 SmartScreen、Gatekeeper 或组织策略拦截时，请停止并保留安全设置。安装按版本分目录，不修改 PATH。自检应返回引擎 `0.1.0-alpha.4` 和协议 `1`。请使用自检给出的绝对路径，回退时改用旧版原路径。旧版下载见 [alpha.3](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.3)、[alpha.2](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2) 和 [alpha.1](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1)。

## 试用新功能

[预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.4)提供两端可逐条运行的命令。下文的 `ce` 代表本版绝对路径。

1. 在安装目录之外的空目录运行 `ce init`，生成灯塔工程。用 `ce dev` 在本机预览本地纯色场景和调色板。预览地址含临时凭据，请勿分享或记录。修改并保存 `lamp.json` 可观察增量更新。资源出错时保留上次可用场景，修正后自动恢复。
2. 按 Ctrl+C 停止预览，运行 `ce report --project game.json --target web --summary`。命令实际构建并报告落盘构成，标准输出为 JSON，摘要写入标准错误。报告不会运行游戏。可用 `--runtime FILE` 导入同一构建指纹的运行样本，用 `--budget FILE` 检查上限。超标或缺测均退出 6，具体原因见 `data.budget.checks`。
3. 单文件 Playable 使用脚本入口，小游戏工程使用本地场景。两者默认启用无损压缩，可加 `--no-compress` 对照。源文件保持原样，部分资源可能没有体积收益。离线 HTML 的字节数、整页 gzip 估算和实际网络下载量须分开看。CLI 安装 ZIP 的大小与游戏包体无关。

小游戏工程支持 TikTok、快手、哔哩哔哩、小米及联盟快游戏（OPPO 或 vivo）。模拟结果不能代替厂商工具验证、审核或真机测试。包中不含平台 SDK 或厂商工具。只构建可信工程，含 `cargo` 资源的项目可能执行本机代码，需另备 Rust、Cargo、Wasm 目标、锁文件和离线依赖。

请保留各自 ZIP 内的 README、[CE 许可](LICENSE) 和 `THIRD_PARTY_NOTICES.txt`。Windows 包含额外的第三方声明。分发生成的页面或工程时，保留适用的版权与许可，并另行核对素材授权。
