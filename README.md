# CE CLI 0.1.0 正式版 · macOS arm64

本次仅发布 macOS arm64，Windows 版暂缓。本版需要 macOS 12 或更高版本的 Apple 芯片 Mac 和原生 arm64 终端。[查看发行说明](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0)

## 安装与自检

打开[固定版本安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0/INSTALL.md)，先审阅命令，再完整执行安装段。也可以把下面这句话交给有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0，用安装器输出的绝对路径核对 data.engine 为 0.1.0，不符就停止。告诉我实际版本和带引号的完整调用命令，不要通过 PATH 查找 CE。

下载 [ce-macos-arm64-0.1.0.zip](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0/ce-macos-arm64-0.1.0.zip) 和[同版 SHA256SUMS](https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0/SHA256SUMS)。本版清单只有一行。仓库根目录的校验单属于 alpha.1，GitHub 自动生成的源码归档不含 CLI。

```text
72b1906a7cb54c28ab15b730f31a8fa1fe43ebc6bbd44b36bbc682a1292e88e8  ce-macos-arm64-0.1.0.zip
```

在 macOS 27.3 arm64 上，以本地镜像验证了安装、自检、从 alpha.7 直接升级及失败回退。未实测最低系统版本或浏览器下载带隔离标记后的首次运行。

程序只有链接器生成的 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。严格验签通过只说明签名完整。本机 `spctl` 评估返回 `rejected`，未带隔离标记的命令行安装与启动成功。Gatekeeper 或组织策略仍可能拦截。遇到拦截、校验失败或系统不匹配时请停止，保留安全设置。

## 从 alpha.7 升级与回退

首次升级前备份工程、索引和原回放，保留旧程序目录。安装目录按版本分开，安装器不会修改 PATH。若旧版排在 PATH 前，直接运行 `ce` 仍可能启动旧版。请用自检输出的完整路径运行本版，工程放在安装目录之外。

```sh
"$HOME/.cliengine/v0.1.0/ce" --version --json
"$HOME/.cliengine/v0.1.0/ce" describe --json
```

两项都应返回 `ok=true`、`version=1`、`data.engine="0.1.0"`。在第二项中确认 `data.cpm.version=1`。失败时停止使用新目录。若曾按 [alpha.7 安装说明](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.7/INSTALL.md)安装，回退时用 `"$HOME/.cliengine/v0.1.0-alpha.7/ce" --version --json` 确认旧版，再用旧程序和备份的原工程、原回放。alpha.7 无法读取新增的 CPM 引用。

**请用录制时的版本读取回放。** 实测用 0.1.0 读取 alpha.7 的记录时，`replay` 和 `inspect` 均以退出码 5 报告引擎版本不符。请保留原记录和对应工程，用原输入在新版中另行录制到新文件。回退时也不要用 alpha.7 读取新版记录。

## 管理开发依赖

用 `"$HOME/.cliengine/v0.1.0/ce" cpm --help` 查看命令。没有包依赖的工程可以沿用原索引。已有 CPM 依赖的工程应保留 `cpm.json` 和 `cpm-lock.json`，核实来源与摘要。项目具备本地包源或已缓存依赖时，在项目目录运行 `"$HOME/.cliengine/v0.1.0/ce" cpm install --locked --offline`。缺少缓存时先确认可信来源，勿把凭据写入地址。

请保留 ZIP 内的 README、LICENSE 和 THIRD_PARTY_NOTICES.txt。本版附件仅含命令行工具包和校验单，不含游戏工程、游戏 Wasm 或平台 SDK。

## 历史版本

旧版 Windows x64 可从 [alpha.7 预发布页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.7)取得，请遵循该版本的安装说明、限制和校验单。其余历史版本见 [alpha.6](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.6)、[alpha.5](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.5)、[alpha.4](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.4)、[alpha.3](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.3)、[alpha.2](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2)、[alpha.1](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.1)。
