# Pachi's Scoop bucket

This bucket packages [Pixstride 1.0.1](https://github.com/pachi-qwq/pixstride/releases/tag/v1.0.1),
a portable image viewer for Windows x64.

## Install

With [Scoop](https://scoop.sh/) and Git installed, run these commands in PowerShell.

```powershell
scoop bucket add pachi https://github.com/pachi-qwq/scoop-bucket
scoop install pixstride
```

The release package is unsigned. Scoop checks the downloaded ZIP against the SHA-256
hash in [the manifest](bucket/pixstride.json). Windows may show an unknown publisher warning.

## Upgrade

Refresh the buckets, then install the latest version listed in this bucket.

```powershell
scoop update
scoop update pixstride
```

## 简体中文

本桶提供 Windows x64 便携看图程序 [Pixstride 1.0.1](https://github.com/pachi-qwq/pixstride/releases/tag/v1.0.1)。

### 安装

装好 [Scoop](https://scoop.sh/) 和 Git 后，在 PowerShell 中运行以下命令。

```powershell
scoop bucket add pachi https://github.com/pachi-qwq/scoop-bucket
scoop install pixstride
```

发布包未签名。Scoop 会用[清单](bucket/pixstride.json)中的 SHA-256 校验下载的 ZIP 文件。
Windows 可能会提示发布者未知。

### 升级

先更新桶，再安装本桶列出的最新版 Pixstride。

```powershell
scoop update
scoop update pixstride
```

## License / 许可

Choose either the MIT License or the Apache License 2.0. See [LICENSE](LICENSE).

本仓库采用双许可，可任选 MIT 或 Apache-2.0。全文见 [LICENSE](LICENSE)。
