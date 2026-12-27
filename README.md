# CE CLI 0.1.0-alpha.2 · macOS arm64 预发布版

CE 可在本地校验场景、回放输入、构建资源，并将脚本项目打包为单个离线 HTML 文件。本版支持按需加入 Web Audio 控制器、定位字体缺字和在字形上传后同步提交底图。

## 安装和自检

适用于 macOS 12 或更高版本的 Apple 芯片 Mac 和原生 arm64 终端。请阅读[本版安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.2/INSTALL.md)，或把下面这句话交给有终端权限的 AI 助手。

> 请按 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.2/INSTALL.md 安装并自检 CE 0.1.0-alpha.2，告诉我实际版本和可直接运行的绝对路径。

从 [v0.1.0-alpha.2 预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2) 下载 `ce-macos-arm64-0.1.0-alpha.2.zip`（1,121,019 字节）和[本版 SHA256SUMS](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.2/SHA256SUMS)。仓库根目录保留的校验单仅供 alpha.1 使用。GitHub 自动生成的源码归档仅含发行说明、校验文件和许可。ZIP 的 SHA-256 为 `178eff8414a177acf89097010d4fa1cb77669447f04a496010d6c3d94455057b`。

安装按版本分开，不改 PATH。工具使用 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。摘要和验签不能证明发布者身份。若校验失败或系统拦截，请停止并保留安全设置。[上一预发布版](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1)仍可单独下载。

## 使用限制

纯脚本或预编译资源只需本包的 `ce`。含 `cargo` 资源的工程会运行本地构建脚本，需另备匹配的 Rust、Cargo、`wasm32-unknown-unknown` 目标、锁文件和离线依赖。只处理可信项目。包内 README 提供可直接运行的离线示例。本包不含游戏、平台 SDK 或开发者工具，资源构建仍需对应宿主加载。

请保留 [CE 的 MIT 许可](LICENSE)和[第三方声明](THIRD_PARTY_NOTICES.txt)。分发含 CE 运行时的页面时请附上适用的版权和许可。使用 `playable.audio` 会自动附入 CE 许可。请另外核对音频、字体和其他素材的授权。
