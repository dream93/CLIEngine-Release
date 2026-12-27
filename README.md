# CE CLI 0.1.0-alpha.5 · Windows x64 与 macOS arm64 预发布版

本版新增输入录制、回放和逐帧查询。你可以录下灯塔场景中的点击，核对灯窗何时点亮，再把同一场景做成限时试玩。

## 安装与自检

阅读[本版安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.5/INSTALL.md)，或把下面这句话交给有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.5/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0-alpha.5，告诉我实际版本和可直接运行的绝对路径。

从[预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.5)下载本机 ZIP 和[同版 SHA256SUMS](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.5/SHA256SUMS)，按安装说明核对摘要。仓库根目录的校验单只适用于 alpha.1。GitHub 自动生成的源码归档不含 CLI。

| 目标环境与下载 | 已测范围与限制 |
| --- | --- |
| [Windows 10/11 x64](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.5/ce-windows-x64-0.1.0-alpha.5.zip)，原生 64 位 Windows PowerShell 5.1 | 仅在托管的 Windows Server 2025 x64 上用本地镜像验证安装和自检，未实测 Windows 10/11 桌面。程序未用 Authenticode 签名，依赖系统自带的 `msvcrt.dll` 等组件，跨版本兼容性有限。 |
| [macOS 12 及以上的 Apple 芯片 Mac](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.5/ce-macos-arm64-0.1.0-alpha.5.zip)，原生 arm64 终端 | 在 macOS 27.3 arm64 验证安装和自检，未实测最低系统版本。使用 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。 |

摘要和临时签名不能证明发布者身份。校验失败或遇到 SmartScreen、Gatekeeper 或组织策略拦截时，请停止并保留安全设置。安装按版本分目录，不修改 PATH。自检应返回引擎 `0.1.0-alpha.5` 和协议 `1`。请使用自检给出的绝对路径，回退时改用旧版原路径。旧版下载见 [alpha.4](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.4)、[alpha.3](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.3)、[alpha.2](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2) 和 [alpha.1](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1)。

## 录下点击并核对第 12 步

下面的 `ce` 代表本版绝对路径。在安装目录之外的空目录逐条运行。输出文件须使用新名称。

1. 用 `ce init` 创建灯塔工程。运行 `ce record --project game.json --out lamp.record.json`，录制场景自带的点击。
2. 运行 `ce inspect --project game.json --record lamp.record.json --tick 12 --entity lamp`。灯窗此时已点亮，`data.entity.active` 应为 `true`。
3. 运行 `ce replay --project game.json --record lamp.record.json --tick 12 --screenshot lamp-12.png`。它会核对全程并导出第 12 步的 CPU 离屏截图。若回放或断言不符，退出码为 5，首个差异见 `diagnostics[0].field`。

## 制作限时试玩

按包内 README 的五秒示例，在工程索引中配置关卡、时长和结束按钮，再用 `ce build --project game.json --target playable --trial demo` 生成可重玩的离线单页。修改工程后请另行录制。微信、抖音、Web 和 Playable 可分别配置试玩。试玩支持本地纯色场景和调色板，不会自动转换任意脚本游戏。

Unity Ads 和 AppLovin 可分别导出单页。在本地文件地址末尾添加 `#preview` 后重新加载即可预览，预览时禁止跳转。投放前请核对商店配置、宿主接口和整页大小。离线预览不能代替渠道审核、真实广告环境或真机测试。

小游戏工程支持 TikTok、快手、哔哩哔哩、小米及联盟快游戏（OPPO 或 vivo）。模拟结果不能代替厂商工具验证、审核或真机测试。包中不含平台 SDK 或厂商工具。只构建可信工程，含 `cargo` 资源的项目可能执行本机代码，需另备 Rust、Cargo、Wasm 目标、锁文件和离线依赖。

请保留各自 ZIP 内的 README、[CE 许可](LICENSE) 和 `THIRD_PARTY_NOTICES.txt`。Windows 包含额外的第三方声明。分发生成的页面或工程时，保留适用的版权与许可，并另行核对素材授权。
