# 安装 CE 0.1.0-alpha.2 命令行工具

适用于 macOS 12 或更高版本的 Apple 芯片 Mac，请在原生 arm64 终端运行。需要访问公开的 GitHub 发行文件，只使用系统命令。无需登录、源码、管理员权限或预装开发工具。

程序使用链接器生成的 ad hoc 临时签名，未经 Apple Developer ID 签名或公证。请先核对本文的版本、来源与[发行页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.2)公布的 ZIP 摘要 `178eff8414a177acf89097010d4fa1cb77669447f04a496010d6c3d94455057b`，并审阅命令。不要执行远程脚本。若 macOS 拦截，请停止并保留安全设置。

可把这一句交给具有终端权限的 AI 助手。

> 请按 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.2/INSTALL.md 安装并自检 CE 0.1.0-alpha.2，告诉我实际版本和可直接运行的绝对路径。

## 安装和自检

确认说明来自 [本版本的公开发行仓](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.2/INSTALL.md)。以下是一条完整的非交互命令。使用 `/bin/sh` 执行整个代码块。只有退出码为 0 且最后一行报告成功才可继续。遇到失败请报告失败阶段，停止使用本次候选，不要绕过系统安全检查。

```sh
(
  set -eu
  PATH=/usr/bin:/bin:/usr/sbin:/sbin
  export PATH
  umask 077
  version='0.1.0-alpha.2'
  source_url='https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.2'
  archive='ce-macos-arm64-0.1.0-alpha.2.zip'
  digest='178eff8414a177acf89097010d4fa1cb77669447f04a496010d6c3d94455057b'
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
    printf '%s  %s\n' "$digest" "$archive" | /usr/bin/cmp -s - SHA256SUMS ||
      fail '发行校验单与此版本不符'
    /usr/bin/shasum -a 256 -c SHA256SUMS || fail '压缩包校验'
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
  (cd "$dir" && printf '%s\n' '90e136706aefe2422bf856bbceb88e040ad604db663c17fd1966661fee169509  ce' '12b6dabfe52c80e70c84ab7f986a1d0652c512516a8161b1bdb62ea4d668f422  LICENSE' 'e3e3298a2d8d71dc86ce7c8848fe76c21f7a99f039e4fe38219acf02951eecbf  THIRD_PARTY_NOTICES.txt' 'f19b5e937dd4f8d4f658fa893063097565ccb0cd8d0b32db96416d2c3e08bcc9  README.md' | /usr/bin/shasum -a 256 -c -) ||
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

## 使用与升级

当前终端和之后的会话都能通过以下完整路径调用。若 PATH 中已有同名程序，请继续使用这里的路径。安装过程不修改 PATH 或 shell 启动文件。

```sh
"$HOME/.cliengine/v0.1.0-alpha.2/ce" --version
"$HOME/.cliengine/v0.1.0-alpha.2/ce" describe --json
```

同版本再次执行会在本地复核文件和命令。已有目录冲突时先检查和备份，安装命令不会替换它。若遇到安装锁，请等正在执行的安装结束。确认没有安装进程后，才可手动移除空锁目录 `$HOME/.cliengine/.install.lock`。

升级时使用新版本的说明，验证成功后再改用新路径。各版本分别保留，回退时直接使用原路径。请保留程序旁的 README、LICENSE 和第三方许可。校验单和本文固定的 SHA-256 校验下载内容。严格验签检查签名完整性，不提供开发者身份认证。

纯脚本和预编译资源无需 Node.js 或 Rust。只构建可信项目。使用 `cargo` 资源会运行项目构建脚本，须另备匹配的 Rust、Cargo、`wasm32-unknown-unknown` 目标、锁文件和离线依赖。参阅安装目录中的 README 获取离线示例、音频和许可说明。包内不含游戏、平台 SDK 或开发者工具。
