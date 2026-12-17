# Debian Setup Guide

Baseline setup for Debian (and Ubuntu, including Debian under WSL 2) configured
with [kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles).

## Contents

- [1. System Update and Base Packages](#1-system-update-and-base-packages)
- [2. Core CLI Tools and Login Shell](#2-core-cli-tools-and-login-shell)
- [3. Install chezmoi](#3-install-chezmoi)
- [4. Apply Dotfiles](#4-apply-dotfiles)
- [5. GPG and SSH](#5-gpg-and-ssh)
- [6. Development Toolchains and Optional Tools](#6-development-toolchains-and-optional-tools)
- [7. Verification Checklist](#7-verification-checklist)

---

## 1. System Update and Base Packages

Update package lists and upgrade installed packages:

```sh
sudo apt update && sudo apt upgrade -y
```

Install base utilities and build prerequisites:

```sh
sudo apt install -y \
  build-essential \
  ca-certificates \
  curl \
  wget \
  git \
  git-lfs \
  gnupg \
  openssh-client \
  locales \
  unzip \
  jq \
  tree
```

Make sure a UTF-8 locale (such as `en_US.UTF-8`) is generated:

```sh
sudo dpkg-reconfigure locales
```

## 2. Core CLI Tools and Login Shell

Install the shell, editor, multiplexer, and search tools used by the dotfiles:

```sh
sudo apt install -y \
  tcsh \
  vim-nox \
  tmux \
  fzf \
  ripgrep \
  fd-find \
  bat
```

On a desktop system with X11, install `xclip` (or `xsel`) for local tmux
clipboard support, and optionally `vim-gtk3` instead of `vim-nox` for `+clipboard`:

```sh
sudo apt install -y xclip vim-gtk3
```

### Debian package name notes

- **`fd` and `bat` symlinks**: Debian installs `fd-find` as `fdfind` and `bat`
  as `batcat` to avoid name collisions. The dotfiles check for `fd` and `bat`
  on `PATH`, so link them into `~/.local/bin` (which both `20-paths.csh` and
  `~/.profile` add to `PATH`):
  ```sh
  mkdir -p ~/.local/bin
  ln -sf "$(command -v fdfind)" ~/.local/bin/fd
  ln -sf "$(command -v batcat)" ~/.local/bin/bat
  ```
- **`eza`**: available directly via `sudo apt install -y eza` on Debian 13
  (Trixie) and newer. On Debian 12 (Bookworm), either install it from the
  official `gierens` apt repository, build it with `cargo install eza`, or omit
  it (`30-aliases.csh` falls back to `ls --color=auto`).
- **`vim`**: `llama.vim` requires Vim 9.1+, and `copilot.vim` requires Vim
  9.0.0185+. Check with `vim --version | head -n 1`.
- **`fzf`**: if your Debian release ships an older `fzf` that lacks flags used
  in `~/.config/fzf/config`, install a newer prebuilt binary from the
  [fzf releases](https://github.com/junegunn/fzf/releases) into `~/.local/bin`.

### Set `tcsh` as the login shell

```sh
chsh -s "$(command -v tcsh)"
```

Log out and back in (or open a new terminal) for the login shell change to take
effect.

## 3. Install chezmoi

This repository requires **chezmoi 2.50.0 or newer**. Install the official
static binary into `~/.local/bin`:

```sh
mkdir -p ~/.local/bin
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"
chezmoi --version
```

## 4. Apply Dotfiles

Preview and apply:

```sh
chezmoi init kaimingguo
chezmoi diff
chezmoi apply
```

Notes on automatic machine detection:

- **WSL 2**: detected automatically (`.runtime = "wsl"`, `.headless = true`).
  See the [WSL 2 section of the Windows Setup Guide](Windows-Setup#6-wsl-2-setup)
  for `wsl2-ssh-agent` and shared Windows GPG / Git Credential Manager setup.
- **Containers and throwaway VMs**: Docker/Podman/LXC containers, Codespaces,
  Dev Containers, and standard VM users (`root`, `ubuntu`, `vagrant`, `vscode`)
  are detected as `.ephemeral = true` and automatically receive the `minimal`
  profile without a prompt. Override explicitly if needed:
  ```sh
  chezmoi init --apply --promptChoice "Select machine profile=individual" kaimingguo
  ```

## 5. GPG and SSH

### Native Debian host

1. Install a pinentry program suitable for your environment:
   ```sh
   sudo apt install -y pinentry-curses
   ```
2. If you use a hardware security key (YubiKey), install smartcard support:
   ```sh
   sudo apt install -y scdaemon pcscd
   sudo systemctl enable --now pcscd
   ```
3. Import your public key and verify your card (`gpg --card-status`), or import
   your offline secret key backup (`gpg --import`).
4. `52-gpg-agents.csh` automatically sets `GPG_TTY`, exports `SSH_AUTH_SOCK`
   from `gpgconf --list-dirs agent-ssh-socket` when no other SSH agent is active,
   and refreshes `gpg-agent`'s startup tty on each interactive shell.

### Remote / SSH access

For a server or workstation accessed over SSH:

```sh
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

`~/.tmux.conf` enables OSC 52 (`set -s set-clipboard on`), so yanking in copy
mode copies directly to your local terminal's clipboard over SSH without X11
forwarding.

## 6. Development Toolchains and Optional Tools

Store machine-local SDK paths and API tokens in `~/.config/csh/login` (mode
`0600`, created once and never overwritten). `20-paths.csh` automatically adds
configured SDK `bin` directories (`ANDROID_HOME`, `JAVA_HOME`, `FLUTTER_HOME`,
`DOTNET_ROOT`, `GOPATH`, `PYTHONUSERBASE`, `~/.cargo/env.tcsh`) to `PATH`.

- **GitHub CLI (`gh`)**: follow the official Debian apt repository instructions
  at [cli.github.com](https://cli.github.com/), then run `gh auth login`.
- **Shell linter** (for checking scripts in `home/bin/`):
  ```sh
  sudo apt install -y shellcheck
  ```
- **Python**:
  ```sh
  sudo apt install -y python3 python3-venv python3-pip
  # Optional: install uv
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Node.js** (required by `copilot.vim` and many LSP servers):
  Install via [nvm](https://github.com/nvm-sh/nvm) (auto-loaded by `~/.bashrc`)
  or from NodeSource / Debian packages.
- **Rust**:
  ```sh
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```
- **Go**:
  Install the official tarball to `/usr/local/go` (or `sudo apt install -y golang-go`).
- **PowerShell 7 (optional)**:
  If `pwsh` is installed, run `chezmoi apply` to deploy
  `~/.config/powershell/Microsoft.PowerShell_profile.ps1`.
- **Docker (optional)**:
  Install Docker Engine from the official Debian repository and add your user
  to the `docker` group (`sudo usermod -aG docker "$USER"`).

## 7. Verification Checklist

- [ ] `tcsh` starts cleanly and `ls`, `cat`, `fd`, `rg`, `fzf`, and `vg` all
      work (including `~/.local/bin/fd` and `~/.local/bin/bat` symlinks).
- [ ] `chezmoi --version` is 2.50.0+ and `chezmoi data` shows the expected
      `profile` and `runtime`.
- [ ] `vim` starts with no warnings; `:LspStatus`, `:Git`, `<leader>ff`, and
      `:Claude`/`:Codex` (if installed) work as expected.
- [ ] `tmux` starts cleanly and OSC 52 / `xclip` copy works.
- [ ] `echo test | gpg --clearsign` succeeds (using `pinentry-curses` natively
      or Windows `gpg.exe` under WSL).
