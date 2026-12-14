# Mesh Code

Installers for [Mesh Code](https://code.meshapi.ai), the coding agent for your desktop, running on [Mesh API](https://meshapi.ai): 1000+ models from one key, with every step under your control.

## Install

**macOS and Linux** (Terminal):

```sh
curl -fsSL https://code.meshapi.ai/install.sh | sh
```

**Windows** (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://code.meshapi.ai/install.ps1 | iex"
```

The installer downloads the current release, checks it against the published `SHA256SUMS`, installs it and tells you when it's done. Want to read it first? [`install.sh`](https://github.com/aifiesta/mesh-code-releases/releases/latest/download/install.sh) and [`install.ps1`](https://github.com/aifiesta/mesh-code-releases/releases/latest/download/install.ps1) are short.

| | Needs | Installs to |
|---|---|---|
| macOS | Apple silicon (M1 or later), macOS 11 Big Sur or later | `/Applications/Mesh Code.app` |
| Windows | 64-bit Windows 10 or 11 | Start menu, like any app |
| Linux | 64-bit Intel or AMD, and `libfuse2` (`sudo apt install libfuse2t64 \|\| sudo apt install libfuse2`) | `~/.local/bin/mesh-code`, plus an app-menu entry |

Intel Macs and ARM Linux aren't supported yet.

## First launch

Open Mesh Code and choose one:

- **Paste a Mesh API key.** Create one at [app.meshapi.ai](https://app.meshapi.ai). It stays on your computer in `~/.mesh-code`, readable only by you.
- **Sign in with Fiesta EP**, if your company uses [Fiesta Enterprise](https://ep.meshapi.ai). Approve in the browser; your company's budget and model choices apply, and nobody copies a key.

## Upgrade

Run the install command again. It replaces the app and keeps your settings.

## Uninstall

- **macOS:** delete `/Applications/Mesh Code.app`.
- **Windows:** Settings → Apps → Mesh Code → Uninstall.
- **Linux:** delete `~/.local/bin/mesh-code` and `~/.local/share/applications/mesh-code.desktop`.

To also remove your key and settings, delete `~/.mesh-code` (on Windows, `%USERPROFILE%\.mesh-code`).

## Download a file yourself

Every [release](https://github.com/aifiesta/mesh-code-releases/releases/latest) has the macOS `.dmg`, the Windows `.exe` and the Linux `.AppImage`, with `SHA256SUMS`. The builds aren't notarised yet, so a `.dmg` downloaded in a browser is blocked by macOS until you run `xattr -dr com.apple.quarantine "/Applications/Mesh Code.app"` after copying it. The install command above avoids this.

This repository holds release files only. Report problems to support@meshapi.ai.
