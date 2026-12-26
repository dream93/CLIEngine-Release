# CE CLI 0.0.0.1

首个测试版，供 macOS Apple Silicon 用户验证场景配置、重放和生成离线 Playable。实测环境为 macOS 27.3、Apple M5。其他系统和芯片未验证。

## 选择下载包

从 [v0.0.0.1 发行页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.0.0.1) 下载下表中的一个 ZIP 和 `SHA256SUMS`，放到同一个空目录中。GitHub 自动生成的 Source code 归档只含说明、校验和许可文件。

| 版本 | 文件 | 选择建议 |
| --- | --- | --- |
| 免配版 | `ce-0.0.0.1-macos-arm64.zip` | 内含官方 Node.js。普通脚本项目可直接生成 Playable |
| 轻量版 | `ce-0.0.0.1-macos-arm64-lite.zip` | 场景校验和重放无需依赖。生成 Playable 需自行准备下文指定的 Node.js |

## 校验和运行

在下载目录打开终端。以下命令默认选择免配版。轻量版用户请将第一行换成 `pkg=ce-0.0.0.1-macos-arm64-lite`。先确认校验结果为 `OK`，失败时请停止并重新下载。

```sh
pkg=ce-0.0.0.1-macos-arm64
grep -F "  $pkg.zip" SHA256SUMS | shasum -a 256 -c -
```

CE 只有链接器生成的临时签名（ad hoc），未经 Apple Developer ID 签名或公证。浏览器下载的文件可能带有隔离标记，macOS 可能阻止运行。请保留系统安全设置，遇到阻止提示时停止，等待签名版本或联系设备管理员。

```sh
unzip "$pkg.zip"
cd "$pkg"
./ce describe --json
```

免配版请保持目录完整，解压路径中不要使用英文冒号。请始终运行顶层的 `ce`。生成 Playable 时，免配版优先从自身目录使用原版签名的 Node.js 26.15.0，无需全局安装，不会把 Node.js 放入 HTML。

用 `describe` 查看帮助和版本。输出的 `data.engine` 为 `0.0.0.1`，顶层 `version` 为 JSON 协议版本 1。此版不支持 `--help` 和 `--version`。命令成功时退出码为 0 且 `ok` 为 true，失败时请查看 `diagnostics`。

## 校验与重放

继续在解压后的目录操作。以下命令在新的临时目录创建一份空场景，不需要 Node.js 或 Rust。

```sh
work=$(mktemp -d "${TMPDIR:-/tmp}/ce.XXXXXXXX") || exit 1
printf '%s\n' '{"version":1,"display":{"design":[360,640],"viewport":[360,640]},"hz":30,"seed":7,"ticks":3,"palette":{},"sprites":[]}' > "$work/scene.json"
./ce check --project "$work/scene.json"
./ce run --project "$work/scene.json"
./ce query --project "$work/scene.json" --tick 1
./ce test --project "$work/scene.json"
```

`check` 校验结构，`run` 给出终态摘要，`query` 检查指定步，`test` 比较两次重放。最后一条命令应返回 `data.verified_steps` 为 3。

## 生成一个离线页面

免配版可以直接运行下面的命令。轻量版请先按下文的「轻量版运行时」一节准备 Node.js，然后回到这里。

继续使用上一步创建的 `work` 目录。场景文件和 Playable 资源索引采用不同格式。索引的 `entry` 指向启动脚本的 ID，资源路径相对于索引所在目录。

```sh
printf '%s\n' '{"version":1,"entry":"boot","assets":[{"id":"boot","kind":"script","path":"boot.js"}]}' > "$work/index.json"
printf '%s\n' 'document.body.textContent = "CE OK";' > "$work/boot.js"
./ce build --project "$work/index.json" --target playable
shasum -a 256 "$work/.ce/playable/index.html"
printf '%s\n' "$work/.ce/playable/index.html"
```

构建成功后，`data.entry` 相对于索引目录，`data.fingerprint` 应与 HTML 的 SHA-256 一致。用现代浏览器打开最后一行指向的文件，应看到 **CE OK**。只需复制该 HTML 即可单独使用。手工修改过的输出须先移走再构建。

- 使用 UTF-8 经典脚本。把本地依赖的 ID 放入脚本的 `imports` 数组，按依赖顺序合并。支持样式、JSON、媒体、Wasm 和许可文本。避免网络请求和动态加载。
- 仅在使用 `cargo` 类型的资源时才需要另备 Rust、Cargo、`wasm32-unknown-unknown` 目标、锁文件和已缓存依赖。Cargo 构建脚本可能执行本机代码，请只处理可信项目。
- `web`、`wechat`、`douyin` 目标生成场景资源清单和对象，接入对应宿主仍需单独完成。此包不含平台开发工具。

## 轻量版运行时

使用轻量版且需要生成 Playable 时，请使用 **Node.js 26.15.0 macOS arm64 官方版**。若终端里已有该版本，可用 `node -p '[process.version, process.platform, process.arch]'` 确认。也可在当前终端单独准备，无需管理员权限或全局安装。以下命令从 [Node.js 官网](https://nodejs.org/dist/v26.15.0/) 下载，按[官方摘要](https://nodejs.org/dist/v26.15.0/SHASUMS256.txt)校验，解出运行时与许可，只在当前终端设置搜索路径。

```sh
runtime=$(mktemp -d "${TMPDIR:-/tmp}/ce-node.XXXXXXXX") &&
(
  cd "$runtime" &&
  curl -q -fL --proto '=https' -o node.tar.xz https://nodejs.org/dist/v26.15.0/node-v26.15.0-darwin-arm64.tar.xz &&
  printf '%s\n' '301ba5407ac685098145d542eebcba79937595064d4b65a57a94321821c2cf1f  node.tar.xz' | shasum -a 256 -c - &&
  tar -xf node.tar.xz --strip-components 1 node-v26.15.0-darwin-arm64/bin/node node-v26.15.0-darwin-arm64/LICENSE &&
  codesign --verify --strict bin/node &&
  ./bin/node -p '[process.version, process.platform, process.arch]'
) && export PATH="$runtime/bin:$PATH"
```

出现 `requires Node.js`、版本不匹配或签名校验失败时请停止，核对平台、版本和下载摘要。免配版出现 `Missing bundled Node.js` 时，请检查是否解压完整。


两种版本的 Playable 都使用预编译的 V8 字节码。V8 构建、处理器特性或运行选项不同可能导致不兼容。只在构建成功后使用输出文件。

## 许可

CE CLI 采用 [MIT 许可](LICENSE)。第三方组件的许可与版权声明见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。 免配版内的官方 Node.js 单独附有完整的 `runtime/LICENSE`。
