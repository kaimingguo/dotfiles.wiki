# Dev Setup Guide

Install the baseline tools from the guide for your operating system, apply
[kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles) with
[chezmoi](https://www.chezmoi.io/), and then add any project-specific
development toolchains.

## Operating System Guides

| Operating System | Primary Package Manager | Default Shell | Notes |
| ---------------- | ----------------------- | ------------- | ----- |
| [macOS](macOS-Setup) | Homebrew | `tcsh` (or `bash`) | Native `pinentry-mac`, Homebrew Vim 9.1+ |
| [Windows](Windows-Setup) | WinGet + Scoop | PowerShell 7 | Covers native Windows, WSL 2, and MSYS2 |
| [Debian](Debian-Setup) | `apt` | `tcsh` / `bash` | Also applies to Ubuntu and Debian under WSL 2 |
| [FreeBSD](FreeBSD-Setup) | `pkg` | `tcsh` (in base) | Supports hosts and jails (`.runtime = "jail"`) |

## Common Post-Install Workflow

Every platform follows the same dotfiles deployment and post-install steps once
its baseline packages and `chezmoi` (>= 2.50.0) are installed.

### 1. Apply the dotfiles

Preview changes before writing to `$HOME`:

```sh
chezmoi init kaimingguo
chezmoi diff
chezmoi apply
```

Or initialize and apply in one step:

```sh
chezmoi init --apply kaimingguo
```

On the first interactive `chezmoi init`, choose a machine profile:

| Profile      | Personal Git identity | Work Git identity |
| ------------ | --------------------- | ----------------- |
| `individual` | yes                   | no                |
| `business`   | no                    | yes               |
| `composite`  | yes                   | yes (for repositories under `**/opt-*/`) |
| `minimal`    | no                    | no (automatic on containers and throwaway machines) |

To pass the profile non-interactively:

```sh
chezmoi init --apply --promptChoice "Select machine profile=composite" kaimingguo
```

### 2. Keep machine-local settings out of Git

Secrets, API tokens, SDK locations, and per-machine overrides live in untracked
local files:

| File | Purpose |
| ---- | ------- |
| `~/.config/csh/login` | `tcsh`: SDK paths (`ANDROID_HOME`, `JAVA_HOME`, `FLUTTER_HOME`, `DOTNET_ROOT`), tokens. Created once (`0600`) and never overwritten. |
| `~/.bash_aliases` | `bash`: extra machine-local aliases |
| `~/.vim_profile` | Vim: settings read before plugins load (`g:ai_assistant`, `g:vimwiki_list`, `g:agent_position`, `g:ctrlsf_backend`) |
| `~/.vim_after` | Vim: settings read after everything else |
| `private-profile.ps1` | PowerShell: local settings placed next to `$PROFILE` |

### 3. Import GPG and SSH keys

Private keys are never stored in the dotfiles repository. On a new machine,
either:

- Attach a hardware security key (e.g., YubiKey), import the public key, and
  run `gpg --card-status`, or
- Import your offline backup (`gpg --import`) and set trust with
  `gpg --edit-key <fingerprint>`.

### 4. Finish Vim setup

`chezmoi apply` automatically clones all Vim packages into Vim's native package
directory (`~/.vim/pack/` on Unix/WSL/MSYS, `~/vimfiles/pack/` on native
Windows) and refreshes them weekly.

- **Language servers**: open a source file and run `:LspInstallServer`, or
  install servers on your `PATH` (for example `clangd`, `rust-analyzer`). Check
  active servers with `:LspStatus`.
- **Inline AI assistant**: defaults to `llama.vim` when `llama-server` is on
  `PATH`, otherwise `copilot.vim`. Override in `~/.vim_profile`:
  ```vim
  let g:ai_assistant = 'copilot'   " 'llama', 'copilot', or 'none'
  ```
- **Coding agents**: `:Claude` and `:Codex` open Claude Code or Codex in a tmux
  pane (inside tmux) or a `:terminal` split (outside tmux). Install the CLI
  tools if you use them.

### 5. Daily dotfiles maintenance

```sh
chezmoi diff        # preview pending changes
chezmoi apply       # apply changes to $HOME
chezmoi update      # pull the latest repository commits and apply
chezmoi doctor      # check chezmoi environment and configuration
```

## References

- [Repository README](https://github.com/kaimingguo/dotfiles/blob/main/README.md)
- [Architecture documentation](https://github.com/kaimingguo/dotfiles/blob/main/docs/architecture.md)
