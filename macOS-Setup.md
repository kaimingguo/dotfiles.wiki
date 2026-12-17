# macOS Setup Guide

Baseline setup for a fresh macOS machine (Apple Silicon or Intel) configured
with [kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles).

## Contents

- [1. System Update and Security](#1-system-update-and-security)
- [2. System Settings](#2-system-settings)
- [3. Xcode Command Line Tools and Homebrew](#3-xcode-command-line-tools-and-homebrew)
- [4. Terminal and Fonts](#4-terminal-and-fonts)
- [5. Core CLI Tools and Login Shell](#5-core-cli-tools-and-login-shell)
- [6. Apply Dotfiles](#6-apply-dotfiles)
- [7. GPG and SSH](#7-gpg-and-ssh)
- [8. Development Toolchains and Apps](#8-development-toolchains-and-apps)
- [9. Verification Checklist](#9-verification-checklist)

---

## 1. System Update and Security

Update macOS before installing developer tools:

```sh
softwareupdate --install --all
```

Or open **System Settings > General > Software Update**.

Check baseline security settings in **System Settings**:

- **Privacy & Security > FileVault**: turn on full-disk encryption.
- **Lock Screen**: require password **Immediately** after screen saver begins
  or display is turned off.
- **Network > Firewall**: enable the firewall.
- **Apple Account > iCloud > Find My Mac**: enable Find My Mac.

## 2. System Settings

Recommended tweaks for day-to-day terminal and editor work:

- **Keyboard**:
  - Set **Key repeat rate** to **Fast** and **Delay until repeat** to
    **Short**.
  - Under **Keyboard Shortcuts > Modifier Keys**, optionally remap
    **Caps Lock** to **Control** or **Escape**.
- **Trackpad**: enable **Tap to click**.
- **Desktop & Dock**: enable **Automatically hide and show the Dock**.
- **Finder**: show file extensions and the path/status bars:
  ```sh
  defaults write NSGlobalDomain AppleShowAllExtensions -bool true
  defaults write com.apple.finder ShowPathbar -bool true
  defaults write com.apple.finder ShowStatusBar -bool true
  defaults write com.apple.finder AppleShowAllFiles -bool true
  killall Finder
  ```

## 3. Xcode Command Line Tools and Homebrew

Install Apple's Command Line Developer Tools (compilers, `make`, `git` stub):

```sh
xcode-select --install
```

Install [Homebrew](https://brew.sh/):

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

On Apple Silicon Macs, Homebrew installs to `/opt/homebrew`; on Intel Macs it
installs to `/usr/local`. Make sure Homebrew's `bin` directory is on your
`PATH` for the current session:

```sh
# Apple Silicon
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify the installation:

```sh
brew doctor
```

## 4. Terminal and Fonts

Install a terminal emulator with true-color (`Tc`) and OSC 52 clipboard
support, plus a monospace Nerd Font:

```sh
brew install --cask iterm2
brew install --cask font-hack-nerd-font
```

Recommended iTerm2 settings (**Settings > Profiles**):

- **General > Working Directory**: *Reuse previous session's directory*.
- **Text**: select **Hack Nerd Font** (or JetBrains Mono / SF Mono).
- **Colors**: import a color preset (for example Atom One Dark or Solarized).
- **Keys > General**: set Left Option key to **Esc+** so `Alt-c` (`fzf`
  directory jump) works in `tcsh` and `bash`.
- **General > Selection**: enable *Applications in terminal may access
  clipboard* so tmux OSC 52 works over SSH.
- **General > Closing**: uncheck quit/close confirmations if preferred.

## 5. Core CLI Tools and Login Shell

Install the core packages used by the dotfiles:

```sh
brew install \
  chezmoi \
  git \
  git-lfs \
  vim \
  tmux \
  tcsh \
  fzf \
  ripgrep \
  fd \
  eza \
  bat \
  gnupg \
  pinentry-mac \
  tree \
  curl \
  jq \
  gh
```

Notes on specific packages:

- **`vim`**: Homebrew installs Vim 9.1+ with full features (`+terminal`,
  `+job`, `+channel`, `+timers`), which is required by `llama.vim`,
  `copilot.vim`, `vim-lsp`, and `:Claude`/`:Codex`. Apple's `/usr/bin/vim` is
  older and lacks several features.
- **`pinentry-mac`**: install this **before** running `chezmoi apply` so
  `~/.gnupg/gpg-agent.conf` picks up its path automatically.
- **`tcsh`**: macOS ships `/bin/tcsh`, or you can use Homebrew's newer build.

### Set `tcsh` as the login shell

If using Homebrew's `tcsh`, register it in `/etc/shells` first:

```sh
# Apple Silicon path (use /usr/local/bin/tcsh on Intel)
BREW_TCSH="$(brew --prefix)/bin/tcsh"
grep -qxF "$BREW_TCSH" /etc/shells || echo "$BREW_TCSH" | sudo tee -a /etc/shells
chsh -s "$BREW_TCSH"
```

To use the macOS built-in `tcsh` instead:

```sh
chsh -s /bin/tcsh
```

> **Note:** On Apple Silicon, ensure `/opt/homebrew/bin` and
> `/opt/homebrew/sbin` are in your `tcsh` `PATH` (either via `/etc/paths.d/` or
> `~/.config/csh/login`).

## 6. Apply Dotfiles

Confirm `chezmoi` is 2.50.0 or newer, then initialize and apply:

```sh
chezmoi --version
chezmoi init kaimingguo
chezmoi diff
chezmoi apply
```

During `chezmoi init`, pick the machine profile (`individual`, `business`,
`composite`, or `minimal`).

What gets configured on macOS:

- `tcsh` (`~/.cshrc`, `~/.login`, `~/.config/csh/`), including macOS app
  aliases (`xcode`, `safari`, `brave`), `eza`, `bat`, `fd`, and `fzf`.
- `bash` (`~/.profile`, `~/.bashrc`, `~/.bash_logout`).
- `git` (`~/.config/git/config`) with profile-based identities and GPG
  signing.
- `gnupg` (`~/.gnupg/gpg-agent.conf`) pointed at `pinentry-mac`.
- `vim` (`~/.vim/`, `~/.vimrc`) with all plugins cloned under `~/.vim/pack/`.
- `tmux` (`~/.tmux.conf`) using `pbcopy` and OSC 52 for the system clipboard.
- Helper scripts in `~/bin/` (`vg`, `fkill`, `fzf-select`, `fzf-preview`,
  `tmux-fzf-window`).
- `ripgrep`, `fzf`, and `pycodestyle` configuration under `~/.config/`.
- PowerShell profile under `~/.config/powershell/` if `pwsh` is installed.

## 7. GPG and SSH

1. Import your GPG public key and connect your hardware key (or import your
   offline secret key backup):
   ```sh
   gpg --card-status
   # or: gpg --import /path/to/secret.asc
   ```
2. Restart `gpg-agent` so the rendered `~/.gnupg/gpg-agent.conf` takes effect:
   ```sh
   gpgconf --kill gpg-agent
   ```
   If you installed `pinentry-mac` after the first apply, run `chezmoi apply`
   again before restarting `gpg-agent`.
3. Test signing (this should pop up the native `pinentry-mac` dialog):
   ```sh
   echo test | gpg --clearsign
   ```
4. `52-gpg-agents.csh` automatically sets `GPG_TTY` and routes `SSH_AUTH_SOCK`
   to `gpg-agent` when no other SSH agent is set. If you use macOS's built-in
   SSH agent with `~/.ssh/` keys instead, add `UseKeychain yes` and
   `AddKeysToAgent yes` to `~/.ssh/config`.
5. Authenticate with GitHub CLI if desired:
   ```sh
   gh auth login
   ```

## 8. Development Toolchains and Apps

Install only the runtimes and tools needed for your projects. Put machine-local
environment variables (`ANDROID_HOME`, `JAVA_HOME`, `FLUTTER_HOME`, API tokens)
in `~/.config/csh/login`; `20-paths.csh` automatically adds their `bin`
directories to `PATH`.

- **Python**:
  ```sh
  brew install python uv
  ```
- **Node.js** (needed for `copilot.vim` and many LSP servers):
  ```sh
  brew install node
  # or install nvm (auto-loaded by ~/.bashrc)
  ```
- **Go**:
  ```sh
  brew install go
  ```
- **Rust**:
  ```sh
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```
  `20-paths.csh` sources `~/.cargo/env.tcsh` and `~/.bashrc` sources
  `~/.cargo/env` automatically.
- **Local LLM completion (`llama.vim`)**:
  ```sh
  brew install llama.cpp
  ```
  When `llama-server` is on `PATH`, Vim defaults to `llama.vim`; otherwise it
  falls back to `copilot.vim`. Override with `let g:ai_assistant = '...'` in
  `~/.vim_profile`.
- **Containers**:
  ```sh
  brew install --cask orbstack
  # or: brew install colima docker docker-compose
  ```
- **PowerShell (optional)**:
  ```sh
  brew install --cask powershell
  chezmoi apply   # deploys ~/.config/powershell/Microsoft.PowerShell_profile.ps1
  ```
- **Desktop apps (optional)**:
  ```sh
  brew install --cask visual-studio-code brave-browser
  ```

## 9. Verification Checklist

- [ ] `echo $SHELL` shows `tcsh` (or your intended shell) and `tcsh` starts
      without errors.
- [ ] `which vim` points to Homebrew's Vim (`vim --version | head -n 1` is
      9.1+) and `:LspStatus` / `:Git` / `<leader>ff` work.
- [ ] `fzf`, `rg`, `fd`, `eza`, `bat`, and `vg` all work from the terminal.
- [ ] `tmux` starts cleanly, `Ctrl-b |` splits vertically, and yanking in copy
      mode copies to the macOS clipboard.
- [ ] `echo test | gpg --clearsign` succeeds with `pinentry-mac`.
- [ ] `git config --list --show-origin` shows `~/.config/git/config` and the
      expected user/signing key for your profile.
