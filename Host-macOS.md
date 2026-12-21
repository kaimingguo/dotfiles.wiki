---
type: Playbook
title: macOS Setup Guide
description: Step-by-step macOS workstation setup using Apple's built-in tools, MacPorts, and plain shell commands.
resource: https://github.com/kaimingguo/dotfiles
tags: [macos, macports, setup]
timestamp: 2026-12-21T00:00:00
---

## Overview

Set up a fresh Mac in order, from system updates to dotfiles. Steps 1–4 are the baseline; everything after that is opt-in.

| Step | Result | Depends on |
| --- | --- | --- |
| [1. Update macOS](#1-update-macos) | Current system and security fixes | — |
| [2. Configure system settings](#2-configure-system-settings) | Disk encryption, firewall, Finder, keyboard | — |
| [3. Install the Command Line Tools](#3-install-the-command-line-tools) | `clang`, `make`, Apple `git` | — |
| [4. Install MacPorts](#4-install-macports) | `port`, with `/opt/local` first on `PATH` | 3 |
| [5. Install CLI tools](#5-install-cli-tools) | Git, GnuPG, Vim, tmux, search tools | 4 |
| [6. Choose a login shell](#6-choose-a-login-shell) | `tcsh` as the login shell | — |
| [7. Set up SSH and GnuPG](#7-set-up-ssh-and-gnupg) | Keys available to Git | 5 for GnuPG |
| [8. Apply the dotfiles](#8-apply-the-dotfiles) | Personal configuration | 5 |
| [9. Install GUI applications](#9-install-gui-applications) | Browsers, editor, utilities | — |

## Requirements

- Apple Silicon or Intel Mac running a macOS release supported by MacPorts
- An administrator account (`sudo`)
- Internet access

All blocks use POSIX `sh`. If your shell is `tcsh`, enter `sh` first. Run one block at a time and stop on errors.

## 1. Update macOS

List the available updates:

```sh
softwareupdate --list
```

Install all of them. This may require a restart:

```sh
sudo softwareupdate --install --all
```

## 2. Configure system settings

### Security

Check the current state:

```sh
fdesetup status
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

If either is off, turn it on in **System Settings**:

- **Privacy & Security** > **FileVault**: store the recovery key somewhere other than this Mac.
- **Network** > **Firewall**
- **Lock Screen**: require a password immediately after the display turns off.

### Finder

Show hidden files, file extensions, the path bar, and the status bar. Finder restarts:

```sh
defaults write com.apple.finder AppleShowAllFiles -bool true
defaults write NSGlobalDomain AppleShowAllExtensions -bool true
defaults write com.apple.finder ShowPathbar -bool true
defaults write com.apple.finder ShowStatusBar -bool true
killall Finder
```

### Keyboard

In **System Settings** > **Keyboard**:

- Set **Key repeat rate** to **Fast** and **Delay until repeat** to **Short**.
- Optionally remap **Caps Lock** under **Keyboard Shortcuts** > **Modifier Keys**.

### Source directory

Keep source code in one directory:

```sh
mkdir -p "$HOME/code"
```

## 3. Install the Command Line Tools

Install them only if no developer directory is configured. A dialog opens; wait for it to finish before continuing:

```sh
xcode-select -p || xcode-select --install
```

Full Xcode is only needed for Apple platform development and a few ports. If you install it, accept its license:

```sh
sudo xcodebuild -license accept
```

## 4. Install MacPorts

### Install the package

Skip this block if `port version` already works. It finds the signed installer for your macOS release (macOS 11 or later), checks its signature, and installs it:

```sh
(
    set -eu
    WORK_DIR=$(mktemp -d)
    trap 'rm -rf "$WORK_DIR"' EXIT

    MAJOR=$(sw_vers -productVersion | cut -d. -f1)
    URL=$(curl -fsSL https://api.github.com/repos/macports/macports-base/releases/latest \
        | sed -n "s/.*\"browser_download_url\": *\"\([^\"]*-${MAJOR}-[A-Za-z]*\.pkg\)\".*/\1/p")
    [ -n "$URL" ] || { echo "No MacPorts installer for macOS ${MAJOR}" >&2; exit 1; }

    curl -fL "$URL" -o "$WORK_DIR/MacPorts.pkg"
    spctl --assess --type install --verbose=2 "$WORK_DIR/MacPorts.pkg"
    sudo installer -pkg "$WORK_DIR/MacPorts.pkg" -target /
)
```

If there is no installer for a newly released macOS, follow the [source installation instructions](https://guide.macports.org/#installing.macports.source).

### Put MacPorts first on PATH

`/opt/local` must come before `/usr/bin`, otherwise Apple's `git` and `vim` are used instead of the MacPorts versions. Directories in `/etc/paths.d` are added after `/etc/paths`, so edit `/etc/paths` itself. This block keeps a backup and can be repeated:

```sh
(
    set -eu
    NEW_PATHS=$(mktemp)
    trap 'rm -f "$NEW_PATHS"' EXIT

    printf '%s\n' /opt/local/bin /opt/local/sbin > "$NEW_PATHS"
    grep -vxF -e /opt/local/bin -e /opt/local/sbin /etc/paths >> "$NEW_PATHS"

    [ -e /etc/paths.orig ] || sudo cp -p /etc/paths /etc/paths.orig
    sudo tee /etc/paths < "$NEW_PATHS" >/dev/null
)
```

Open a new terminal window, then update the ports tree:

```sh
sudo port selfupdate
```

## 5. Install CLI tools

Review the dependency list before accepting each transaction.

Core tools used by the dotfiles:

```sh
sudo port install \
    chezmoi git git-lfs gnupg2 tmux starship \
    fzf ripgrep fd bat eza jq tree
```

Vim with Python, Ruby, and Perl support:

```sh
sudo port install vim +python314 +ruby34 +perl
```

### Optional tools

Install only what you need:

| Purpose | Ports |
| --- | --- |
| GNU userland | `gawk grep gsed gnutar gmake gettext` |
| Git hosting CLIs | `gh glab` |
| Text and data | `yq dos2unix the_silver_searcher` |
| Network and system | `wget htop` |
| Chat | `weechat` |
| AI coding CLI | `claude-code` |
| Vim GUI | `MacVim` |
| Password manager | `keepassxc` |

For example:

```sh
sudo port install gh yq htop
```

The GNU tools are installed with a `g` prefix (`gsed`, `gtar`), so Apple's versions remain the default.

## 6. Choose a login shell

macOS includes `tcsh`, so no extra package is needed:

```sh
chsh -s /bin/tcsh
```

<details>
<summary>Alternative: use the newer MacPorts build</summary>

Register the shell before selecting it:

```sh
sudo port install tcsh
grep -qxF /opt/local/bin/tcsh /etc/shells || echo /opt/local/bin/tcsh | sudo tee -a /etc/shells
chsh -s /opt/local/bin/tcsh
```

Switch back to `/bin/tcsh` before uninstalling the port, or new terminals will fail to start.

</details>

The change applies to new login sessions.

## 7. Set up SSH and GnuPG

### SSH

Create a key if you do not already have one. `ssh-keygen` asks before overwriting an existing file; answer `n` to keep it:

```sh
ssh-keygen -t ed25519
```

Store its passphrase in the macOS Keychain:

```sh
ssh-add --apple-use-keychain "$HOME/.ssh/id_ed25519"
```

To load it automatically after a restart, `~/.ssh/config` needs the following. Check whether your dotfiles already provide it:

```text
Host *
    AddKeysToAgent yes
    UseKeychain yes
```

Incoming SSH is off by default. Enable it only if needed under **System Settings** > **General** > **Sharing** > **Remote Login**.

### GnuPG

The `gnupg2` port uses `pinentry-mac` by default. With a hardware key connected, check that it is detected:

```sh
gpg --card-status
```

Without one, import your offline backup with `gpg --import`. Never store private keys in the dotfiles repository.

## 8. Apply the dotfiles

Download [kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles) and preview the changes. `chezmoi init` asks for a machine profile:

```sh
chezmoi init kaimingguo
chezmoi diff
```

If the preview looks right, apply it:

```sh
chezmoi apply
```

Restart `gpg-agent` to pick up the new configuration:

```sh
gpgconf --kill gpg-agent
```

## 9. Install GUI applications

These blocks use only tools included with macOS. `curl` downloads do not carry the quarantine flag that triggers Gatekeeper's first-launch check, so `spctl` checks the signature explicitly before anything is copied.

### Applications in a disk image

Set `URL` and `APP` from the table. The block stops if the application is already installed, since these applications update themselves:

```sh
(
    set -eu
    URL='https://dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg'
    APP='Google Chrome.app'

    [ ! -e "/Applications/$APP" ] || { echo "$APP is already installed"; exit 0; }

    WORK_DIR=$(mktemp -d)
    trap 'hdiutil detach "$WORK_DIR/mnt" -quiet 2>/dev/null || true; rm -rf "$WORK_DIR"' EXIT
    mkdir "$WORK_DIR/mnt"

    curl -fL "$URL" -o "$WORK_DIR/app.dmg"
    hdiutil attach "$WORK_DIR/app.dmg" -nobrowse -readonly -quiet -mountpoint "$WORK_DIR/mnt"
    spctl --assess --type execute --verbose=2 "$WORK_DIR/mnt/$APP"
    ditto "$WORK_DIR/mnt/$APP" "/Applications/$APP"
)
```

| `APP` | `URL` |
| --- | --- |
| `Google Chrome.app` | `https://dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg` |
| `Brave Browser.app` | `https://referrals.brave.com/latest/Brave-Browser-universal.dmg` |
| `Visual Studio Code.app` | `https://update.code.visualstudio.com/latest/darwin-universal-dmg/stable` |
| `Raycast.app` | `https://www.raycast.com/download` |
| `Keka.app` | `https://d.keka.io` |
| `calibre.app` | `https://calibre-ebook.com/dist/osx` |
| `Spotify.app` (Apple Silicon) | `https://download.scdn.co/SpotifyARM64.dmg` |

### Google Drive

Google Drive ships an installer package inside its disk image:

```sh
(
    set -eu
    WORK_DIR=$(mktemp -d)
    trap 'hdiutil detach "$WORK_DIR/mnt" -quiet 2>/dev/null || true; rm -rf "$WORK_DIR"' EXIT
    mkdir "$WORK_DIR/mnt"

    curl -fL https://dl.google.com/drive-file-stream/GoogleDrive.dmg -o "$WORK_DIR/drive.dmg"
    hdiutil attach "$WORK_DIR/drive.dmg" -nobrowse -readonly -quiet -mountpoint "$WORK_DIR/mnt"
    spctl --assess --type install --verbose=2 "$WORK_DIR/mnt/GoogleDrive.pkg"
    sudo installer -pkg "$WORK_DIR/mnt/GoogleDrive.pkg" -target /
)
```

### Other applications

Download these from the vendor:

- [Android Studio](https://developer.android.com/studio)
- [Cyberduck](https://cyberduck.io/download/)
- [GIMP](https://www.gimp.org/downloads/)
- [Obsidian](https://obsidian.md/download)
- [Podman Desktop](https://podman-desktop.io/downloads)
- [VLC](https://www.videolan.org/vlc/download-macosx.html)
- [VeraCrypt](https://veracrypt.io/en/Downloads.html): for the FUSE-T build, install [FUSE-T](https://www.fuse-t.org/) first

## Verification

Run in a new terminal window:

```sh
xcode-select -p
port version
command -v git vim gpg chezmoi
dscl . -read "/Users/$(id -un)" UserShell
ssh-add -l
chezmoi status
```

Expected:

- `git`, `vim`, `gpg`, and `chezmoi` resolve to `/opt/local/bin`.
- `UserShell` is the shell selected in step 6.
- `ssh-add -l` lists your key.
- `chezmoi status` prints nothing when the dotfiles are fully applied.

## Maintenance

Update the ports tree, review what is outdated, then upgrade:

```sh
sudo port selfupdate
port outdated
```

```sh
sudo port upgrade outdated
```

After upgrading to a new major macOS release, follow the [MacPorts migration guide](https://trac.macports.org/wiki/Migration) before installing or upgrading ports.

## Fallback

Without MacPorts, Apple's `git`, `vim`, `ssh`, `tcsh`, and `zsh` still work. Steps 5 and 8 can be skipped without affecting the rest of the system.

## Troubleshooting

- **Apple's `git` or `vim` is still used**: check that `/opt/local/bin` is the first line of `/etc/paths`, then open a new terminal. A macOS upgrade can reset this file; repeat the [PATH step](#put-macports-first-on-path).
- **Restore the original `PATH`**: run `sudo cp -p /etc/paths.orig /etc/paths`.
- **`spctl` reports `rejected`**: do not install the file. Download it again from the vendor's website.
- **Undo a Finder setting**: delete its key, for example `defaults delete com.apple.finder AppleShowAllFiles`, then run `killall Finder`.
- **Remove a port**: run `sudo port uninstall --follow-dependencies <port>`, replacing `<port>` with its name.

## References

- [MacPorts Guide](https://guide.macports.org/)
- [chezmoi documentation](https://www.chezmoi.io/)
- [Apple: macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac)
