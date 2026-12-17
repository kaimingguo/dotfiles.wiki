# FreeBSD Setup Guide

Baseline setup for FreeBSD hosts and jails configured with
[kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles).

## Contents

- [1. System Update and `pkg` Bootstrap](#1-system-update-and-pkg-bootstrap)
- [2. Login Shell and UTF-8 Locale](#2-login-shell-and-utf-8-locale)
- [3. Core CLI Tools](#3-core-cli-tools)
- [4. Apply Dotfiles (Hosts and Jails)](#4-apply-dotfiles-hosts-and-jails)
- [5. GPG and SSH](#5-gpg-and-ssh)
- [6. Development Toolchains and Optional Tools](#6-development-toolchains-and-optional-tools)
- [7. Verification Checklist](#7-verification-checklist)

---

## 1. System Update and `pkg` Bootstrap

On a FreeBSD host (skip `freebsd-update` inside jails whose base system is
updated from the host):

```sh
freebsd-update fetch install
```

Bootstrap and update `pkg`:

```sh
pkg bootstrap -f
pkg update && pkg upgrade -y
```

FreeBSD defaults to the `quarterly` package branch. If you want newer versions
of `chezmoi`, `vim`, `eza`, or `ripgrep`, switch to the `latest` branch:

```sh
mkdir -p /usr/local/etc/pkg/repos
cat <<'EOF' > /usr/local/etc/pkg/repos/FreeBSD.conf
FreeBSD: { url: "pkg+https://pkg.FreeBSD.org/${ABI}/latest" }
EOF
pkg update -f
```

Install `doas` or `sudo` for non-root administration:

```sh
pkg install -y doas
# Example /usr/local/etc/doas.conf:
# permit persist :wheel
```

## 2. Login Shell and UTF-8 Locale

`tcsh` is part of the FreeBSD base system (`/bin/tcsh`). Set it as your login
shell:

```sh
chsh -s /bin/tcsh
```

Configure a UTF-8 locale in `~/.login_conf` so `vim`, `tmux`, `fzf`, and `eza`
render Unicode cleanly:

```text
me:\
    :charset=UTF-8:\
    :lang=en_US.UTF-8:
```

Compile the login capability database, then log out and back in:

```sh
cap_mkdb ~/.login_conf
```

## 3. Core CLI Tools

Install the baseline packages:

```sh
pkg install -y \
  chezmoi \
  git \
  git-lfs \
  vim \
  tmux \
  fzf \
  ripgrep \
  fd-find \
  eza \
  bat \
  gnupg \
  pinentry-curses \
  tree \
  curl \
  jq \
  gh
```

Notes on FreeBSD packages:

- **`vim`**: install the full `vim` package (not `vim-tiny`) so Vim 9.1+ is
  built with `+terminal`, `+job`, `+channel`, and `+timers`, required by
  `vim-lsp`, `llama.vim`, `copilot.vim`, and `:Claude`/`:Codex`.
- **`chezmoi`**: verify `chezmoi --version` is **2.50.0 or newer**. If the
  `quarterly` branch ships an older build, switch to `latest` or install the
  prebuilt binary to `~/.local/bin`:
  ```sh
  mkdir -p ~/.local/bin
  sh -c "$(curl -fsLS get.chezmoi.io)" -- -b "$HOME/.local/bin"
  ```
- **X11 desktop clipboard**: on a desktop FreeBSD install, also add `xclip` or
  `xsel` (`pkg install -y xclip`). Over SSH, `~/.tmux.conf` uses OSC 52
  automatically.
- **`fd-find`**: on FreeBSD, the `fd-find` package installs the binary directly
  as `/usr/local/bin/fd` (no symlink needed, unlike Debian).

## 4. Apply Dotfiles (Hosts and Jails)

Preview and apply:

```sh
chezmoi init kaimingguo
chezmoi diff
chezmoi apply
```

### FreeBSD Jails

`home/.chezmoi.toml.tmpl` runs `sysctl -n security.jail.jailed`. Inside a
jail:

- `.runtime` is automatically set to `"jail"`.
- `.headless` is set to `true`.

If you provision jails non-interactively, pass the profile on the command line:

```sh
chezmoi init --apply --promptChoice "Select machine profile=minimal" kaimingguo
```

### What gets configured on FreeBSD

- `tcsh` (`~/.cshrc`, `~/.login`, `~/.config/csh/`), with BSD `ls -G` fallback
  when `eza` is absent and `eza`/`bat`/`fd`/`fzf` integrations when installed.
- `bash` (`~/.profile`, `~/.bashrc`, `~/.bash_logout`) if you also install
  `bash`.
- `git` (`~/.config/git/config`), `ripgrep`, `fzf`, and `pycodestyle` under
  `~/.config/`.
- `vim` (`~/.vim/`, `~/.vimrc`) with native packages under `~/.vim/pack/`.
- `tmux` (`~/.tmux.conf`) and helper scripts in `~/bin/`.

## 5. GPG and SSH

### `gpg-agent` and `pinentry`

`52-gpg-agents.csh` sets `GPG_TTY`, routes `SSH_AUTH_SOCK` through
`gpgconf --list-dirs agent-ssh-socket` (unless another SSH agent already set
it), and updates the agent tty on each interactive shell.

On FreeBSD, `~/.gnupg/gpg-agent.conf` is not overwritten by chezmoi (it is
only rendered on macOS for `pinentry-mac`). If you want to pin a specific
pinentry program, add it manually to `~/.gnupg/gpg-agent.conf`:

```ini
pinentry-program /usr/local/bin/pinentry-curses
```

Then restart the agent:

```sh
gpgconf --kill gpg-agent
```

### Hardware security keys (YubiKey) on a FreeBSD host

```sh
pkg install -y pcsc-lite ccid
sysrc pcscd_enable=YES
service pcscd start
```

Grant your user access to the USB device via `/etc/devfs.rules` if running as a
non-root user, then check with `gpg --card-status`.

### OpenSSH server

Enable `sshd` for remote access:

```sh
sysrc sshd_enable=YES
service sshd start
```

## 6. Development Toolchains and Optional Tools

Put machine-local SDK locations (such as `JAVA_HOME /usr/local/openjdk21`) and
secrets in `~/.config/csh/login` (mode `0600`). `20-paths.csh` picks up
`JAVA_HOME`, `GOPATH`, `PYTHONUSERBASE`, `DOTNET_ROOT`, `ANDROID_HOME`,
`FLUTTER_HOME`, and `~/.cargo/env.tcsh` automatically.

- **Build tools & shellcheck**:
  ```sh
  pkg install -y gmake cmake llvm hs-ShellCheck
  ```
- **Python**:
  ```sh
  pkg install -y python3 py311-pip
  ```
- **Go**:
  ```sh
  pkg install -y go
  ```
- **Rust**:
  ```sh
  pkg install -y rust
  # or: pkg install -y rustup-init && rustup-init
  ```
- **Node.js** (needed for `copilot.vim` and many LSP servers):
  ```sh
  pkg install -y node npm
  ```
- **Java**:
  ```sh
  pkg install -y openjdk21
  ```
  Then add `setenv JAVA_HOME /usr/local/openjdk21` to `~/.config/csh/login`.
- **GNU Bash (optional)**:
  ```sh
  pkg install -y bash bash-completion
  ```

## 7. Verification Checklist

- [ ] `locale` reports `en_US.UTF-8` and `tcsh` starts cleanly.
- [ ] `chezmoi --version` is 2.50.0+ and `chezmoi data` shows `"runtime": "native"`
      (host) or `"runtime": "jail"` (jail).
- [ ] `vim --version | head -n 1` is 9.1+ and `:LspStatus`, `:Git`, and
      `<leader>ff` work.
- [ ] `fzf`, `rg`, `fd`, `eza`, `bat`, and `vg` work from `tcsh`.
- [ ] `tmux` starts cleanly and OSC 52 copy works over SSH.
- [ ] `echo test | gpg --clearsign` succeeds with `pinentry-curses`.
