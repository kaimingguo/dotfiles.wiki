# Windows Setup Guide

Baseline setup for Windows 10 (version 2004 / Build 19041+) and Windows 11
configured with [kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles).

This repository supports three Windows environments:

- **Native Windows** (PowerShell 7, Windows Terminal, native Vim, Git for
  Windows, Gpg4win)
- **WSL 2** (full Linux environment, e.g., Debian, sharing Windows GPG and Git
  Credential Manager)
- **MSYS2** (optional POSIX shell and MinGW/Clang build toolchains)

Set up the native Windows baseline first, then add WSL 2 and/or MSYS2 as
needed.

## Contents

- [1. Windows Settings and Prerequisites](#1-windows-settings-and-prerequisites)
- [2. Package Managers: WinGet and Scoop](#2-package-managers-winget-and-scoop)
- [3. Windows Terminal](#3-windows-terminal)
- [4. Native Windows Dotfiles](#4-native-windows-dotfiles)
- [5. Git, GPG, and OpenSSH](#5-git-gpg-and-openssh)
- [6. WSL 2 Setup](#6-wsl-2-setup)
- [7. MSYS2 Setup (Optional)](#7-msys2-setup-optional)
- [8. Verification Checklist](#8-verification-checklist)

---

## 1. Windows Settings and Prerequisites

1. Run **Settings > Windows Update** until the system is current.
2. Enable **Developer Mode** under **Settings > System > For developers**
   (Windows 11) or **Settings > Update & Security > For developers** (Windows
   10). This allows unprivileged symbolic links, which chezmoi uses for
   `~/.config -> %LOCALAPPDATA%` and `~/_vimrc -> vimfiles/init.vim`.
3. Open PowerShell and allow local scripts to run:
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

## 2. Package Managers: WinGet and Scoop

Use **WinGet** for system tools, runtimes, and GUI applications, and **Scoop**
for user-space UNIX command-line utilities and fonts.

### WinGet (Administrator or standard PowerShell)

If `winget` is missing or outdated on Windows 10, install/update **App
Installer** from the Microsoft Store.

Install the baseline packages:

```powershell
$packages = @(
    'Microsoft.WindowsTerminal',
    'Microsoft.PowerShell',
    'Git.Git',
    'GnuPG.Gpg4win',
    'twpayne.chezmoi',
    'vim.vim',
    'GitHub.cli',
    'BurntSushi.ripgrep.MSVC',
    'sharkdp.fd',
    'junegunn.fzf',
    'sharkdp.bat',
    'Starship.Starship',
    'Microsoft.OpenSSH.Preview'
)

foreach ($pkg in $packages) {
    winget install --id $pkg --source winget --accept-package-agreements --accept-source-agreements
}
```

Optional packages:

```powershell
# Editor and C/C++ build tools
winget install Microsoft.VisualStudioCode --source winget
winget install Microsoft.VisualStudio.Community --source winget
winget install Kitware.CMake Ninja-build.Ninja --source winget
```

Update WinGet packages periodically with:

```powershell
winget upgrade --all
```

### Scoop (standard user PowerShell — never run elevated)

[Scoop](https://scoop.sh/) provides clean UNIX ports without polluting system
directories. Our PowerShell profile sets `$env:PAGER = 'less'` and works well
with BusyBox/GNU utilities.

```powershell
if (-not (Test-Path ~/scoop)) {
    Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
}

# Install BusyBox first, then standalone utilities
scoop install busybox-lean less diffutils dos2unix file gawk grep gzip make sed tar unzip zip wget

# Optional: Nerd Font for Windows Terminal and Starship
scoop bucket add nerd-fonts
scoop install Hack-NF
```

Update Scoop packages with:

```powershell
scoop update *
```

## 3. Windows Terminal

Launch **Windows Terminal** (installed by default on Windows 11) and open
**Settings** (`Ctrl+,`):

- **Startup > Default profile**: set to **PowerShell** (PowerShell 7, `pwsh`),
  or to your WSL distribution if you primarily work in Linux.
- **Startup > Default terminal application**: set to **Windows Terminal**.
- **Profiles > Defaults**:
  - **Appearance > Font face**: `Hack Nerd Font` or `Cascadia Code`.
  - **Appearance > Cursor shape**: `Filled box` (pairs well with Vi mode in
    PSReadLine).
  - **Advanced > Bell notification style**: `None`.
- **Interaction**: enable *Automatically copy selection to clipboard* if you
  prefer X11/tmux-style copy behavior.

## 4. Native Windows Dotfiles

### How `~/.config` works on native Windows

On native Windows, XDG-aware tools (Git, chezmoi, ripgrep, fzf) read from
`~/.config`, while Windows applications use `%LOCALAPPDATA%`
(`~/AppData/Local`).

Before every `chezmoi apply`, `.chezmoiscripts/run_before_link-config.ps1`
automatically creates `~/.config` as a symbolic link (or a junction when
unprivileged symlinks are unavailable) pointing to `%LOCALAPPDATA%`, and
chezmoi writes the actual config files into `~/AppData/Local/`.

> **Important:** If a real `~/.config` directory already exists, the script
> will warn you and leave it untouched. Move any files you want to keep from
> `~/.config` into `%LOCALAPPDATA%`, remove `~/.config`, and re-run
> `chezmoi apply`.

### Initialize and apply

Open a **PowerShell 7** (`pwsh`) window and run:

```powershell
chezmoi --version
chezmoi init kaimingguo
chezmoi diff
chezmoi apply
```

What gets deployed on native Windows:

- `~/AppData/Local/git/config` (and `config-work` for the `composite` profile)
- `~/AppData/Local/fzf/config` and `~/AppData/Local/ripgrep/config`
- `~/vimfiles/` and `~/_vimrc` (symlink to `vimfiles/init.vim`), plus native
  Vim packages cloned into `~/vimfiles/pack/`
- `~/.pycodestyle`
- PowerShell profiles under `~/Documents/PowerShell/` and
  `~/Documents/WindowsPowerShell/` (see OneDrive note below)

Unix-only files (`~/bin/`, `~/.bashrc`, `~/.cshrc`, `~/.tmux.conf`, `~/.gnupg/`)
are skipped automatically.

### PowerShell profile and OneDrive Documents

The shared profile works in both PowerShell 7 and Windows PowerShell 5.1
(UTF-8 console encoding, Vi mode in `PSReadLine`, `vim`/`ssh`/`patch` aliases,
`less` pager, MSYS2 launcher functions, and `starship` prompt in PowerShell 7).

If OneDrive backs up your `Documents` folder (redirecting it to
`~/OneDrive/Documents`), `.chezmoiignore` intentionally **skips** `~/Documents/`
so chezmoi and OneDrive do not overwrite each other. In that case:

- Keep your profile synced through OneDrive, and pin the `PowerShell` and
  `WindowsPowerShell` folders ("Always keep on this device", or
  `attrib +p -u`) so non-interactive SSH sessions can load the profile.
- Put machine-local PowerShell settings in `private-profile.ps1` next to
  `$PROFILE`; the profile loads it automatically when present.

## 5. Git, GPG, and OpenSSH

### GPG (Gpg4win)

- `~/.gnupg` is **not** managed by chezmoi on Windows; Gpg4win manages
  `%APPDATA%\gnupg\`.
- When `C:\Program Files\GnuPG\bin\gpg.exe` exists, `chezmoi apply`
  automatically configures `[gpg] program` in Git.
- Import your public/secret keys or attach your YubiKey (`gpg --card-status`).
- If you want Gpg4win's `gpg-agent` to serve SSH keys on Windows and WSL, add
  the following to `%APPDATA%\gnupg\gpg-agent.conf` and restart `gpg-agent`
  (`gpgconf --kill gpg-agent`):
  ```ini
  enable-putty-support
  enable-win32-openssh-support
  ```

### OpenSSH

Enable the Windows `ssh-agent` service (in an Administrator PowerShell):

```powershell
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

Optional: enable `sshd` for incoming SSH connections (Administrator
PowerShell):

```powershell
# Use PowerShell 7 as the default shell for SSH sessions
New-ItemProperty -Path 'HKLM:\SOFTWARE\OpenSSH' -Name DefaultShell `
    -Value "$env:LOCALAPPDATA\Microsoft\WindowsApps\pwsh.exe" `
    -PropertyType String -Force

Set-Service sshd -StartupType Automatic
Start-Service sshd
```

To repair `~/.ssh` file permissions after copying keys from another machine:

```powershell
$fix = Resolve-Path 'C:\Program Files\OpenSSH*\FixUserFilePermissions.ps1' -ErrorAction Ignore | Select-Object -First 1
if ($fix) { & $fix }
```

### Line endings and PowerShell Git caveats

- Configure `core.autocrlf` per repository with `.gitattributes` when mixing
  Windows and Unix checkouts.
- In PowerShell, quote Git arguments containing `:` or `.` (for example
  `git push origin ':refs/heads/branch'`).
- Remember `.git` is hidden on Windows; `Remove-Item -Recurse -Force` is needed
  to delete a repository folder, and never run `Remove-Item -Recurse -Force *`
  inside a repository.

## 6. WSL 2 Setup

WSL 2 provides a full Linux kernel and pairs directly with the
[Debian Setup](Debian-Setup) guide.

### Install WSL 2 with Debian

In an Administrator PowerShell:

```powershell
wsl --install -d Debian
```

Reboot if prompted, launch **Debian** from the Start menu, create your Linux
username and password, and update packages:

```sh
sudo apt update && sudo apt upgrade
```

Store Linux project files inside the Linux filesystem (for example `~/src`),
**not** under `/mnt/c/`, for performance and proper POSIX permissions. You can
browse Linux files from Windows Explorer at `\\wsl$\Debian`.

To restart WSL if it ever hangs:

```powershell
wsl --shutdown
```

### Apply dotfiles inside WSL

Follow the [Debian Setup](Debian-Setup) guide inside WSL to install `tcsh`,
`vim`, `tmux`, `fzf`, `ripgrep`, `fd`, `bat`, `eza`, and `chezmoi`, then run:

```sh
chezmoi init --apply kaimingguo
```

Under `.runtime == "wsl"`, the dotfiles automatically configure:

- **Git GPG signing**: uses Windows `C:/Program Files/GnuPG/bin/gpg.exe`
  translated through `wslpath -u`.
- **Git Credential Manager**: uses Windows Git for Windows'
  `git-credential-manager.exe` so credentials are shared with the host.
- **Bash `gpg` alias**: aliases `gpg` to Windows `gpg.exe`.
- **tmux clipboard**: pipes yanked text to `clip.exe` alongside OSC 52.

### SSH agent forwarding in WSL (`wsl2-ssh-agent`)

Both `tcsh` (`52-gpg-agents.csh`) and `bash` (`~/.bashrc`) automatically start
and wire up `SSH_AUTH_SOCK` if `~/.local/bin/wsl2-ssh-agent` is installed.

Download the latest release of
[wsl2-ssh-agent](https://github.com/mame/wsl2-ssh-agent) inside WSL:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://github.com/mame/wsl2-ssh-agent/releases/latest/download/wsl2-ssh-agent \
  -o ~/.local/bin/wsl2-ssh-agent
chmod +x ~/.local/bin/wsl2-ssh-agent
```

Open a new WSL shell and verify with `ssh-add -l`.

### VS Code with WSL

Install the **WSL** extension (`ms-vscode-remote.remote-wsl`) in VS Code on
Windows, then open projects directly from WSL with `code .`.

## 7. MSYS2 Setup (Optional)

If you need a native Windows POSIX shell or MinGW/Clang build toolchains:

```powershell
winget install --id MSYS2.MSYS2 --source winget
```

When MSYS2 is installed at `C:\msys64` (or `%DevDrive%\msys64`), our
PowerShell profile automatically defines `msys2`, `ucrt64`, `clang64`,
`mingw64`, and `mingw32` commands to enter each environment.

Inside an MSYS2 shell, update and install core packages:

```sh
pacman -Syu
pacman -S --needed git vim tmux fzf mingw-w64-ucrt-x86_64-ripgrep mingw-w64-ucrt-x86_64-fd
```

> **Note:** An MSYS2 environment initialized with chezmoi gets
> `.runtime = "msys"` and keeps its own `~/.config` inside the MSYS home
> (`~/.profile` exports `XDG_*` paths via `cygpath -m`). Do **not** point MSYS2
> `db_home` at `%USERPROFILE%` if you also use the native Windows
> `~/.config -> %LOCALAPPDATA%` symlink with chezmoi.

## 8. Verification Checklist

- [ ] Developer Mode is enabled and `Get-Item ~/.config` shows a SymbolicLink
      or Junction to `%LOCALAPPDATA%`.
- [ ] PowerShell 7 starts cleanly with Vi mode and `starship` prompt (if
      installed), and `$env:EDITOR` points to `vim.exe`.
- [ ] `vim` loads `~/_vimrc` -> `~/vimfiles/init.vim` and packages under
      `~/vimfiles/pack/`.
- [ ] `git config --list --show-origin` shows `AppData/Local/git/config` and
      `gpg.program` pointing to `gpg.exe`.
- [ ] (WSL) `chezmoi data` reports `"runtime": "wsl"`, `ssh-add -l` lists your
      Windows keys, and `git commit -S` signs via Windows `gpg.exe`.
