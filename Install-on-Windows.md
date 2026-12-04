# Install herdr-nvim on Windows (Herdr app)

These steps install the `ditdafivo/herdr-nvim` fork into the Herdr desktop app on a Windows x64 laptop. The bundle is published as the [desktop-remote-8a01c2e release](https://github.com/ditdafivo/herdr-nvim/releases/tag/desktop-remote-8a01c2e).

## Requirements

- Herdr desktop app installed and open.
- PowerShell 5.1 or PowerShell 7. No administrator access or Git Bash is needed.
- Neovim 0.10 or newer. If it is missing, the installer offers to install it for the current user.

## Install

Open PowerShell and run:

```powershell
$bundleUrl = 'https://github.com/ditdafivo/herdr-nvim/releases/download/desktop-remote-8a01c2e/herdr-nvim-app-x86_64-pc-windows-msvc.tar.gz'
$bundlePath = Join-Path $env:TEMP 'herdr-nvim-app-x86_64-pc-windows-msvc.tar.gz'

Invoke-WebRequest -UseBasicParsing -Uri $bundleUrl -OutFile $bundlePath
Invoke-WebRequest -UseBasicParsing -Uri "$bundleUrl.sha256" -OutFile "$bundlePath.sha256"

& ([scriptblock]::Create((irm 'https://raw.githubusercontent.com/ditdafivo/herdr-nvim/main/install.ps1'))) -App -Bundle $bundlePath
```

The checksum file must sit next to the bundle. The installer checks it before unpacking. The `-Bundle` option makes the installer use this fork release's bundle directly.

If you want the installer to install Neovim without prompting, add `-InstallNvim` to the final command. Otherwise, accept or decline the install prompt when it appears.

## Remote spaces

The Windows laptop runs the local Herdr app integration. Remote spaces are supported on saved Linux machines with x86_64 or ARM64 processors. Open a space on a saved Linux machine and use Files as usual; the bundle includes the matching Linux workers. Remote Windows machines are not supported.

## Remove

With the Herdr app open and `$bundlePath` still set in PowerShell, run:

```powershell
& ([scriptblock]::Create((irm 'https://raw.githubusercontent.com/ditdafivo/herdr-nvim/main/install.ps1'))) -App -Uninstall -Bundle $bundlePath
```

Save work in open Neovim panes before uninstalling. If the installer reports that an editor is still in use, close it and run the uninstall command again.
