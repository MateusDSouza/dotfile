# dotfiles

My dev setup for macOS, Ubuntu and Windows 11: one command takes a fresh machine to a working one.

## Why the terminal is green

I was 17, watching *The Matrix* trilogy, when I first thought about studying computer science.
I ended up studying electrical engineering instead and years later I taught myself programming with courses and curiosity.

I kept the green-on-black Matrix look anyway. Those films gave me my first spark of love for computing,
and the theme reminds me why I'm here.

So the terminal, Ghostty, uses the green `HaX0R Gr33N` theme (`theme` in `ghostty/.config/ghostty/config`).
Change that line to use your own colours.

VS Code is not green. It uses the standard GitHub Dark Default theme (`workbench.colorTheme` in `vscode/settings.json`).

## Install

**macOS / Ubuntu**

```sh
git clone https://github.com/MateusDSouza/dotfiles ~/dotfiles
~/dotfiles/bootstrap.sh
```

**Windows 11** — Windows apps on the host, everything else inside WSL2 Ubuntu:

```powershell
# 1. In an Administrator PowerShell (from a downloaded copy of this repo)
Set-ExecutionPolicy -Scope Process Bypass; .\bootstrap.ps1
```

```sh
# 2. Reboot if asked, open "Ubuntu", then the same as Linux:
git clone https://github.com/MateusDSouza/dotfiles ~/dotfiles
~/dotfiles/bootstrap.sh
```

Before step 2, make sure the Windows clock is correct. WSL takes its time from Windows, and apt
refuses Ubuntu's package lists with `Release file ... is not valid yet` if the clock is behind:

- Settings → Time & language → Date & time: turn on **Set time automatically** and
  **Set time zone automatically**, then click **Sync now**.
- Run `wsl --shutdown`, reopen Ubuntu, and check that `date` shows the real local time.

`bootstrap.sh` first runs `preflight.sh`, which checks that every repository the install downloads from
(apt, Homebrew, GitHub, PyPI, the VS Code Marketplace, Docker, Snap) is reachable. If one isn't, it stops
before installing anything and tells you which. You can also run it on its own with `just preflight`.

The script is safe to re-run. Existing real files that would be replaced by symlinks are first renamed to `*.bak`.

Then, on any OS, set your git identity (kept out of the repo):

```sh
git config -f ~/.gitconfig.local user.name  "Mateus De Souza"
git config -f ~/.gitconfig.local user.email "you@example.com"
```

## What runs where

| | macOS | Ubuntu | Windows 11 |
| --- | --- | --- | --- |
| CLI tools (`Brewfile`) | Homebrew | Homebrew | Homebrew, inside WSL |
| Terminal | Ghostty | Ghostty (snap) | Windows Terminal → WSL |
| VS Code | cask | snap | winget |
| Docker | Docker Desktop | Docker Engine | Docker Desktop (WSL integration) |
| Docker Sandboxes (`sbx`) | cask (Apple Silicon) | `.deb` (`just sbx`) | winget + `.deb` inside WSL |
| Shell, configs | stow symlinks | stow symlinks | stow symlinks, inside WSL |
| Python 3.14 + tools | uv | uv | uv, inside WSL |

| Piece | File |
| --- | --- |
| CLI tools; macOS apps under `if OS.mac?` | `Brewfile` |
| Python version + global tools | `justfile` (`python`), `python/uv-tools.txt` |
| Ubuntu apps | `justfile` (`apps-linux`) |
| Windows apps, WSL | `bootstrap.ps1` |
| Shell, git, tmux, Ghostty, Starship | `zsh/`, `git/`, `tmux/`, `ghostty/`, `starship/` |
| Network check before install | `preflight.sh` |
| VS Code settings, theme, extensions | `vscode/settings.json`, `vscode/extensions.txt` |
| navi cheatsheets | `navi/cheats/` |

Each config folder mirrors `$HOME`, so `ghostty/.config/ghostty/config` becomes `~/.config/ghostty/config`. Configs are symlinks: edit them in place, commit, done.

## Day to day

```sh
just              # list recipes
just preflight    # check network access to every repository
just install      # everything (idempotent)
just update       # upgrade brew, uv, uv tools, python
just check        # what's missing
just capture      # dump what's on this machine, to diff against the repo
```

Other Python versions: `uv python install 3.12 3.13`; per project: `uv python pin 3.12`.

## Secrets

Never commit them. Machine-specific env vars and tokens go in `~/.zshrc.local`, sourced if it exists.
# dotfile
# dotfile
