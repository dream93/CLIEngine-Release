# 安装 CE 0.1.0-alpha.7 命令行工具

适用于 macOS 12 及以上的 Apple 芯片 Mac 和 Windows 10/11 x64。 需要访问公开的 GitHub 发行文件，只使用系统命令。无需登录、源码、管理员权限或预装开发工具。

可把这一句交给具有终端权限的 AI 助手。

> 请读取 https://raw.githubusercontent.com/dream93/CLIEngine-Release/v0.1.0-alpha.7/INSTALL.md ，自动识别系统和架构，仅按匹配段落安装并自检 CE 0.1.0-alpha.7，告诉我实际版本和可直接运行的绝对路径。

先确认说明来自[本版本的发行仓](https://github.com/dream93/CLIEngine-Release/blob/v0.1.0-alpha.7/INSTALL.md)，核对[发行页](https://github.com/dream93/CLIEngine-Release/releases/tag/v0.1.0-alpha.7)的摘要并审阅命令。不要执行远程脚本。系统与架构不匹配、校验失败或系统拦截时请停止，保留原有系统安全设置。

安装不会更改 PATH。请使用自检输出的绝对路径，在版本目录之外创建工程。版本目录只保留原有四个文件。包内 README 中的相对路径示例供手动解压使用。升级前保留上一版目录和回放原件。安装或自检失败时沿用旧版绝对路径。安装成功后按 README 核对单页与回放使用的 Wasm 摘要。

## Windows 10/11 x64 安装和自检

仅在原生 64 位 Windows PowerShell 5.1 中执行以下完整代码块。ZIP 的 SHA-256 为 `11de044d2945daf704526640d8c49633550fde50067f2310783056de692818c6`。ce.exe 未使用 Authenticode 签名。若 SmartScreen 或其他系统策略拦截，请停止。只在报告 OK 后使用输出的绝对路径。复装会核对已有文件，升级按版本并存，失败时使用旧版原路径。

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $ProgressPreference = 'SilentlyContinue'
  $version = '0.1.0-alpha.7'
  $base = 'https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.7/'
  $archive = 'ce-windows-x64-0.1.0-alpha.7.zip'
  $digest = '11de044d2945daf704526640d8c49633550fde50067f2310783056de692818c6'
  $pins = [Collections.Hashtable]::new([StringComparer]::Ordinal)
  $pins.Add('ce.exe', '3f7105f59c2fa82fa2fa2b9e6afd93af61885bc2a6c2c998382c245324af454d')
  $pins.Add('README.md', '4ea310916ee5a5aceb8ca068b4b0847d4bfdce8447fbbc4b843d188cf3941f4b')
  $pins.Add('LICENSE', '12b6dabfe52c80e70c84ab7f986a1d0652c512516a8161b1bdb62ea4d668f422')
  $pins.Add('THIRD_PARTY_NOTICES.txt', '1833de8e616139d48d708d5de39b83ad83b60313af82036a927043ed94d827f2')

  function Confirm-Directory($path) {
    $attrs = [IO.File]::GetAttributes($path)
    if (!($attrs -band [IO.FileAttributes]::Directory) -or ($attrs -band [IO.FileAttributes]::ReparsePoint)) {
      throw 'Expected a local directory without redirection'
    }
  }
  function Get-ReleaseFile($name) {
    $uri = $base + $name
    $file = [IO.Path]::Combine($stage, $name)
    Invoke-WebRequest -UseBasicParsing -Uri $uri -OutFile $file -TimeoutSec 120
    return $file
  }
  function Confirm-Hash($path, $expected) {
    $hash = Get-FileHash -LiteralPath $path -Algorithm SHA256
    if ($hash.Hash.ToLowerInvariant() -cne $expected) { throw 'SHA-256 mismatch' }
  }

  $lock = $null
  $stage = $null
  $step = 'Windows 10/11 x64 and native 64-bit PowerShell'
  try {
    if ($PSVersionTable.PSVersion -lt [version]'5.1' -or ![Environment]::Is64BitProcess -or
        $env:PROCESSOR_ARCHITECTURE -ne 'AMD64') {
      throw 'Unsupported shell'
    }
    $os = Get-CimInstance -ClassName Win32_OperatingSystem -Property Version
    $cpu = Get-CimInstance -ClassName Win32_Processor -Property Architecture | Select-Object -First 1
    if ([version]$os.Version -lt [version]'10.0' -or $cpu.Architecture -ne 9) {
      throw 'Unsupported platform'
    }
    $step = 'local user profile'
    $userDir = $env:USERPROFILE
    if ($userDir -notmatch '^[A-Za-z]:\\[^\\]' -or [IO.Path]::GetFullPath($userDir) -cne $userDir) {
      throw 'Invalid profile'
    }
    Confirm-Directory $userDir
    $root = [IO.Path]::Combine($userDir, '.cliengine')
    $dest = [IO.Path]::Combine($root, 'v' + $version)
    [void][IO.Directory]::CreateDirectory($root)
    Confirm-Directory $root
    $step = 'exclusive install lock'
    $lock = [IO.FileStream]::new([IO.Path]::Combine($root, '.install.lock'),
        [IO.FileMode]::CreateNew, [IO.FileAccess]::Write, [IO.FileShare]::None, 4096, [IO.FileOptions]::DeleteOnClose)
    $step = 'verify version directory'
    $dir = $dest
    if ([IO.Directory]::GetFileSystemEntries($root, 'v' + $version).Length -eq 0) {
      $step = 'temporary directory'
      $tmp = [IO.Path]::Combine($root, '.stage.' + [Guid]::NewGuid().ToString('N'))
      [void][IO.Directory]::CreateDirectory($tmp)
      Confirm-Directory $tmp
      $stage = $tmp
      $dir = [IO.Path]::Combine($stage, 'ce-windows-x64')
      [void][IO.Directory]::CreateDirectory($dir)
      $step = 'download SHA256SUMS'
      $sums = Get-ReleaseFile 'SHA256SUMS'
      $step = 'verify SHA256SUMS'
      $mac = 'ce-macos-arm64-' + $version + '.zip'
      $pattern = '\A1c8f0f428fa336a02edfc91a740c085acf0b122acd85f89a5e916bee584f8cb9  ' + [regex]::Escape($mac) + '\n' + $digest + '  ' + [regex]::Escape($archive) + '\n\z'
      if ([Text.Encoding]::ASCII.GetString([IO.File]::ReadAllBytes($sums)) -cnotmatch $pattern) {
        throw 'Unexpected release manifest'
      }
      $step = 'download Windows ZIP'
      $zip = Get-ReleaseFile $archive
      $step = 'verify Windows ZIP'
      Confirm-Hash $zip $digest
      $step = 'extract Windows ZIP'
      Add-Type -AssemblyName System.IO.Compression.FileSystem
      # Preserve the download zone when extracting with .NET.
      $zone = ('[ZoneTransfer]', 'ZoneId=3', '') -join [Environment]::NewLine
      if (Get-Item -LiteralPath $zip -Stream '*' | Where-Object { $_.Stream -eq 'Zone.Identifier' }) {
        $zone = Get-Content -LiteralPath $zip -Stream Zone.Identifier -Raw
      }
      $package = [IO.Compression.ZipFile]::OpenRead($zip)
      try {
        if ($package.Entries.Count -ne $pins.Count) { throw 'Unexpected ZIP entries' }
        foreach ($entry in $package.Entries) {
          if (!$pins.ContainsKey($entry.Name) -or $entry.FullName -cne ('ce-windows-x64/' + $entry.Name)) {
            throw 'Unexpected ZIP member'
          }
          $path = [IO.Path]::Combine($dir, $entry.Name)
          [IO.Compression.ZipFileExtensions]::ExtractToFile($entry, $path, $false)
          Set-Content -LiteralPath $path -Stream Zone.Identifier -Value $zone -NoNewline -Encoding ASCII
        }
      } finally { $package.Dispose() }
    }

    $step = 'verify version directory'
    Confirm-Directory $dir
    $files = [IO.Directory]::GetFileSystemEntries($dir)
    if ($files.Length -ne $pins.Count) { throw 'Unexpected file count' }
    foreach ($path in $files) {
      $name = [IO.Path]::GetFileName($path)
      if (!$pins.ContainsKey($name) -or
          ([IO.File]::GetAttributes($path) -band ([IO.FileAttributes]::Directory -bor [IO.FileAttributes]::ReparsePoint))) {
        throw 'Unexpected member'
      }
      Confirm-Hash $path ($pins[$name])
    }
    $exe = [IO.Path]::Combine($dir, 'ce.exe')
    foreach ($command in '--version', 'describe') {
      $step = 'ce.exe ' + $command + ' --json'
      $json = & $exe $command --json
      if ($LASTEXITCODE -ne 0) { throw 'CE command failed' }
      $report = ConvertFrom-Json -InputObject ($json -join [Environment]::NewLine)
      if ($report.ok -isnot [bool] -or !$report.ok -or
          ($report.version -isnot [int] -and $report.version -isnot [long]) -or $report.version -ne 1 -or
          $report.data.engine -isnot [string] -or $report.data.engine -cne $version) {
        throw 'Invalid CE response'
      }
    }
    if ($stage) {
      $step = 'publish version directory'
      [IO.Directory]::Move($dir, $dest)
    }
  } catch {
    throw ('CE ' + $version + ' install failed at ' + $step)
  } finally {
    try {
      if ($stage) { [IO.Directory]::Delete($stage, $true) }
    } finally {
      if ($lock) { $lock.Dispose() }
    }
  }
  'CE ' + $version + ' OK ' + [IO.Path]::Combine($dest, 'ce.exe')
}
```

## macOS arm64 安装和自检

仅在 Apple 芯片 Mac 的原生 arm64 终端使用 `/bin/sh` 执行整个代码块。只有退出码为 0 且最后一行报告成功才可继续。遇到失败请报告失败阶段。ZIP 的 SHA-256 为 `1c8f0f428fa336a02edfc91a740c085acf0b122acd85f89a5e916bee584f8cb9`。

```sh
(
  set -eu
  PATH=/usr/bin:/bin:/usr/sbin:/sbin
  export PATH
  umask 077
  version='0.1.0-alpha.7'
  source_url='https://github.com/dream93/CLIEngine-Release/releases/download/v0.1.0-alpha.7'
  archive='ce-macos-arm64-0.1.0-alpha.7.zip'
  digest='1c8f0f428fa336a02edfc91a740c085acf0b122acd85f89a5e916bee584f8cb9'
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
    printf '%s\n' '1c8f0f428fa336a02edfc91a740c085acf0b122acd85f89a5e916bee584f8cb9  ce-macos-arm64-0.1.0-alpha.7.zip' '11de044d2945daf704526640d8c49633550fde50067f2310783056de692818c6  ce-windows-x64-0.1.0-alpha.7.zip' | /usr/bin/cmp -s - SHA256SUMS ||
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
  (cd "$dir" && printf '%s\n' '2cc8da3f3768748998d7b7d219c2774914ac101a217bf641c083656c38d96ae3  ce' '12b6dabfe52c80e70c84ab7f986a1d0652c512516a8161b1bdb62ea4d668f422  LICENSE' 'c37da2d72530d16aa32e0920c5bee82c095d78412c54930e83a4fe2370234361  THIRD_PARTY_NOTICES.txt' '006a2b10f256cae6b274535f38de8ad18b6afc6e8ae5797cbefcc1b6eced0176  README.md' | /usr/bin/shasum -a 256 -c -) ||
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

### macOS 使用与升级

当前终端和之后的会话都能通过以下完整路径调用。若 PATH 中已有同名程序，请继续使用这里的路径。安装过程不修改 PATH 或 shell 启动文件。

```sh
"$HOME/.cliengine/v0.1.0-alpha.7/ce" --version
"$HOME/.cliengine/v0.1.0-alpha.7/ce" describe --json
```

同版本再次执行会在本地复核文件和命令。已有目录冲突时先检查和备份，安装命令不会替换它。若遇到安装锁，请等正在执行的安装结束。确认没有安装进程后，才可手动移除空锁目录 `$HOME/.cliengine/.install.lock`。

升级时使用新版本的说明，验证成功后再改用新路径。各版本分别保留，回退时直接使用原路径。请保留程序旁的 README、LICENSE 和第三方许可。校验单和本文固定的 SHA-256 校验下载内容。程序使用本地临时签名，严格验签检查签名完整性，不提供开发者身份认证或 Apple 公证。
