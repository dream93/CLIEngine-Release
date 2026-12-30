# 安装 CE 0.1.0 命令行工具正式版

本次仅发布 macOS arm64，Windows 版暂缓。本版需要 macOS 12 或更高版本的 Apple 芯片 Mac 和原生 arm64 终端。

在 macOS 27.3 arm64 上，以本地镜像验证了安装、自检、从 alpha.7 直接升级及失败回退。未实测最低系统版本或浏览器下载带隔离标记后的首次运行。

程序只有链接器生成的 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。严格验签通过只说明签名完整。本机 `spctl` 评估返回 `rejected`，未带隔离标记的命令行安装与启动成功。Gatekeeper 或组织策略仍可能拦截。遇到拦截、校验失败或系统不匹配时请停止，保留安全设置。

需要访问公开的 GitHub 发行文件，只使用系统命令。无需登录、源码、管理员权限或预装开发工具。

可把这一句交给具有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0，用安装器输出的绝对路径核对 data.engine 为 0.1.0，不符就停止。告诉我实际版本和带引号的完整调用命令，不要通过 PATH 查找 CE。

先确认说明来自[本版本的发行仓](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0/INSTALL.md)，核对[发行页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0)的摘要并审阅命令。不要执行远程脚本。系统与架构不匹配、校验失败或系统拦截时请停止，保留原有系统安全设置。

安装不会更改 PATH。请使用自检输出的绝对路径，在版本目录之外创建工程。版本目录只保留原有四个文件。包内 README 中的相对路径示例供手动解压使用。升级前保留上一版目录和回放原件。安装或自检失败时沿用旧版绝对路径。安装成功后，按 ZIP 内 README 的“核对完整游戏使用的 Wasm”一节核对单页与回放的模块摘要。

可从公开的 `0.1.0-alpha.7` 直接升级，无需安装中间版本。先保留旧目录、工程备份和回放原件。旧程序不识别 CPM 依赖，回退时使用原工程索引。若旧版安装在默认目录，可用 `"$HOME/.cliengine/v0.1.0-alpha.7/ce" --version --json` 确认 `data.engine` 为 `0.1.0-alpha.7` 后继续使用旧版。

**请用录制时的版本读取回放。** 实测用 0.1.0 读取 alpha.7 的记录时，`replay` 和 `inspect` 均以退出码 5 报告引擎版本不符。请保留原记录和对应工程，用原输入在新版中另行录制到新文件。回退时也不要用 alpha.7 读取新版记录。

## macOS arm64 安装和自检

仅在 Apple 芯片 Mac 的原生 arm64 终端使用 `/bin/sh` 执行整个代码块。只有退出码为 0 且最后一行报告成功才可继续。遇到失败请报告失败阶段。ZIP 的 SHA-256 为 `72b1906a7cb54c28ab15b730f31a8fa1fe43ebc6bbd44b36bbc682a1292e88e8`。

```sh
(
  set -eu
  PATH=/usr/bin:/bin:/usr/sbin:/sbin
  export PATH
  umask 077
  version='0.1.0'
  source_url='https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0'
  archive='ce-macos-arm64-0.1.0.zip'
  digest='72b1906a7cb54c28ab15b730f31a8fa1fe43ebc6bbd44b36bbc682a1292e88e8'
  fail() { printf 'CE %s 安装失败，%s\n' "$version" "$1" >&2; exit 1; }
  [ "$(/usr/bin/uname -s)" = Darwin ] && [ "$(/usr/bin/uname -m)" = arm64 ] ||
    fail '需要原生 macOS arm64 终端'
  product=$(/usr/bin/sw_vers -productVersion) || fail '无法读取 macOS 版本'
  major=${product%%.*}
  case "$major" in ''|*[!0-9]*) fail '无法识别 macOS 版本' ;; esac
  [ "$major" -ge 12 ] || fail '需要 macOS 12 或更高版本'
  case ${HOME:-} in /?*) ;; *) fail '用户目录无效' ;; esac
  root="$HOME/.cliengine"
  dest="$root/v$version"
  [ ! -L "$root" ] || fail '安装根目录是符号链接'
  /bin/mkdir -p "$root" || fail '无法创建用户目录'
  lock="$root/.install.lock"
  /bin/mkdir "$lock" || fail '另一次安装正在进行或安装锁尚未清理'
  work=''
  cleanup() {
    if [ -n "$work" ]; then /bin/rm -rf "$work"; fi
    /bin/rmdir "$lock"
  }
  trap cleanup EXIT
  trap 'exit 1' HUP INT TERM
  work=$(/usr/bin/mktemp -d "$root/.stage.XXXXXXXX") || fail '无法创建临时目录'
  cd "$work"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    [ -d "$dest" ] && [ ! -L "$dest" ] || fail '版本路径被占用'
    dir=$dest
  else
    for file in SHA256SUMS "$archive"; do
      /usr/bin/curl -q --proto '=https' --proto-redir '=https' -fsSL --max-time 120 \
        -o "$file" "$source_url/$file" || fail "下载 $file"
    done
    printf '%s\n' '72b1906a7cb54c28ab15b730f31a8fa1fe43ebc6bbd44b36bbc682a1292e88e8  ce-macos-arm64-0.1.0.zip' | /usr/bin/cmp -s - SHA256SUMS ||
      fail '发行校验单与此版本不符'
    printf '%s  %s\n' "$digest" "$archive" | /usr/bin/shasum -a 256 -c - || fail '压缩包校验'
    /usr/bin/ditto -x -k "$archive" "$work/unpacked" || fail '解压'
    dir="$work/unpacked/ce-macos-arm64"
  fi
  [ -d "$dir" ] && [ ! -L "$dir" ] || fail '版本目录无效'
  for item in "$dir"/* "$dir"/.[!.]* "$dir"/..?*; do
    [ -e "$item" ] || [ -L "$item" ] || continue
    case ${item##*/} in
      ce|README.md|LICENSE|THIRD_PARTY_NOTICES.txt) ;;
      *) fail '版本目录含其他文件，已保留原件' ;;
    esac
  done
  for file in ce README.md LICENSE THIRD_PARTY_NOTICES.txt; do
    [ -f "$dir/$file" ] && [ ! -L "$dir/$file" ] || fail "缺少普通文件 $file"
  done
  (cd "$dir" && printf '%s\n' 'cdf990f95b61be926e72454d3e1fc50a7973ce121a9833a71b82893d8018d9bb  ce' '12b6dabfe52c80e70c84ab7f986a1d0652c512516a8161b1bdb62ea4d668f422  LICENSE' 'bb06897125d869054fd2733d52a1f524ab3f1ebdd660ab03d019f1de0beb785c  THIRD_PARTY_NOTICES.txt' '3b1700f20a99de05145dea0293ac0daa9a936b26b1c453111276158f4363529b  README.md' | /usr/bin/shasum -a 256 -c -) ||
    fail '版本目录存在冲突或内容不完整，已保留原文件'
  [ -x "$dir/ce" ] || fail '命令不可执行，请检查版本目录'
  /usr/bin/codesign --verify --strict --all-architectures "$dir/ce" || fail '代码签名校验'
  for command in --version describe; do
    "$dir/ce" "$command" --json > report.json || fail "运行 $command"
    [ "$(/usr/bin/plutil -extract ok raw -expect bool -o - report.json)" = true ] &&
    [ "$(/usr/bin/plutil -extract version raw -expect integer -o - report.json)" = 1 ] &&
    [ "$(/usr/bin/plutil -extract data.engine raw -expect string -o - report.json)" = "$version" ] ||
      fail "$command 版本或协议不符"
  done
  if [ "$dir" != "$dest" ]; then
    [ ! -e "$dest" ] && [ ! -L "$dest" ] || fail '版本路径被占用'
    /bin/mv "$dir" "$dest" || fail '写入版本目录'
  fi
  printf 'CE %s 安装与自检成功，命令路径为 %s/ce\n' "$version" "$dest"
)
```

## 安装后核对版本

安装不修改 PATH。即使旧版排在前面，也请始终使用以下带引号的本版路径。逐条执行，前两条的 `data.engine` 必须都是 `0.1.0`，第二条的 `data.cpm.version` 和第三条的 `data.version` 都应为 1。出错或不符时停止，回退请用旧版原路径。

macOS arm64

```sh
"$HOME/.cliengine/v0.1.0/ce" --version
"$HOME/.cliengine/v0.1.0/ce" describe --json
"$HOME/.cliengine/v0.1.0/ce" cpm --help
```

仅在已审查清单和锁且有缓存或本地包源的工程目录内执行 `"$HOME/.cliengine/v0.1.0/ce" cpm install --locked --offline`。

### macOS 复装与回退

同版本再次执行会在本地复核文件和命令。已有目录冲突时先检查和备份，安装命令不会替换它。若遇到安装锁，请等正在执行的安装结束。确认没有安装进程后，才可手动移除空锁目录 `$HOME/.cliengine/.install.lock`。

升级时使用新版本的说明，验证成功后再改用新路径。各版本分别保留，回退时直接使用原路径。请保留程序旁的 README、LICENSE 和第三方许可。校验单和本文固定的 SHA-256 校验下载内容。程序使用本地临时签名，严格验签检查签名完整性，不提供开发者身份认证或 Apple 公证。
