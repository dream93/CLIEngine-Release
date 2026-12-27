# CE CLI 0.1.0-alpha.1 · macOS arm64

本包为 Apple Silicon 版预发布工具，对应标签 `v0.1.0-alpha.1` 和文件 `ce-macos-arm64-0.1.0-alpha.1.zip`。含一个原生 `ce`、中文说明、项目许可和第三方声明。可校验场景、回放输入、构建资源，并从本地脚本项目生成可单独打开的 Playable HTML。

## 下载

从 [v0.1.0-alpha.1 预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1) 下载 `ce-macos-arm64-0.1.0-alpha.1.zip`（1,112,135 字节）和 `SHA256SUMS`。GitHub 自动生成的 Source code 归档仅含说明、许可和校验文件。请使用上述 ZIP 安装命令行工具。

ZIP 的 SHA-256 为 `17bd80630e43124f136ff0030c07c0c1aec2759d4892b3cf59d03fecdfcfe943`。

## 适用范围

此包仅支持 macOS arm64。原生 CLI 可构建资源清单和对象，也可把纯脚本项目打包成离线 Playable。Web、微信和抖音的资源构建结果还需对应宿主加载。拼装完整小游戏工程、导入平台开发者工具和接入 SDK 均需另行配置。本包未随附 SDK 或工程拼装工具。

## 校验和安装

将 ZIP 与同一次发行的 `SHA256SUMS` 放在同一空目录，先比对发行页公布的摘要，再执行以下命令。校验失败请停止。

```sh
shasum -a 256 -c SHA256SUMS &&
unzip ce-macos-arm64-0.1.0-alpha.1.zip &&
cd ce-macos-arm64 &&
codesign --verify --strict ./ce &&
./ce --version &&
./ce describe --json
```

两个查询都应返回 `ok` 为 true、`data.engine` 为 `0.1.0-alpha.1`，顶层 `version` 为协议号 1。命令失败时查看 `diagnostics` 和退出码。

**签名限制**　本包只有链接器生成的临时签名（ad hoc），未经 Apple Developer ID 签名或公证，未验证从浏览器下载后的系统放行。校验和与本地验签不能证明发布者身份。macOS 可能阻止运行下载文件，遇到系统拦截请停止并联系设备管理员，保留系统安全设置。

## 制作最小离线页面

在上一步解压后的目录中运行。请先确认上一步的两个查询均成功，再在临时目录创建自己的资源索引和启动脚本，不需要 Node.js、Rust 或网络。

```sh
work=$(mktemp -d) || exit 1
printf '%s\n' '{"version":1,"entry":"boot","assets":[{"id":"boot","kind":"script","path":"boot.js"}]}' > "$work/index.json"
printf '%s\n' 'document.body.textContent = "CE OK";' > "$work/boot.js"
./ce build --project "$work/index.json" --target playable
shasum -a 256 "$work/.ce/playable/index.html"
```

成功后，`data.entry` 相对于索引目录，`data.fingerprint` 应与 HTML 的 SHA-256 一致。单独复制生成的 HTML，断网后用现代浏览器打开可见 **CE OK**。多项目可用 `--out-dir .ce/playable/my-game` 分开输出。只处理可信输入，失败时勿沿用之前的输出。

生成的页面会包含按资源选择的浏览器运行时。对外分发含有 CE 运行时代码的页面时，请保留适用的 CE 版权及 MIT 许可。页面只会汇集项目提供的许可声明。涉及第三方脚本、字体或素材时，分发者须自行核对授权，随成品附所需声明。使用 `cargo` 类型的资源还需要相应 Rust、Cargo、`wasm32-unknown-unknown` 目标、锁文件和离线缓存，项目构建脚本可能执行本机代码。远程资源分包不能直接用于单文件 Playable。

## 验证范围

验证环境为 macOS 27.3、Apple M5。覆盖本机解压、CLI 查询、离线构建、桌面 Chrome 的 WebGPU 与 WebGL 2 触摸模拟。微信、抖音只覆盖本地宿主模拟。未验证其他芯片或系统、手机真机、商店审核及公证下载放行。此包不含游戏、平台 SDK、开发者工具或外部服务。

CE 使用 MIT 许可，请保留 [LICENSE](LICENSE)。第三方许可与版权见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
