# TMANTIS — Remote Terminal App for Native AI Agents

![TMANTIS Remote Terminal App for Native AI Agents](https://tmantis.com/assets/og-tmantis-remote-terminal.png)

**Official site & downloads:** [tmantis.com](https://tmantis.com/) · [Download & Setup](https://tmantis.com/download/) · [Agent Browser](https://tmantis.com/agent-browser/)

TMANTIS is a free, zero-account **native Rust CLI workspace (`mantis-host`)** that runs inside your real terminal on Windows, Linux, WSL, and macOS—and pairs directly to your phone over encrypted peer-to-peer UDP.

Claude Code, Codex CLI, Antigravity, local Qwen, and ordinary shells run completely natively and untouched inside your real terminal. No Electron wrapper bloat, no account creation, and no Tailscale, SSH, `tmux`, or port-forwarding setup.

---

## Why developers use TMANTIS

- **Native Rust CLI workspace inside your real terminal:** Sessions auto-group by project folder, earn automatic AI titles per project, and stream a live working tail with unmistakable `working` / `!` (needs you) / `✓` (done) badges.
- **Veteran keyboard speed & persistence:** Jump across active sessions with `1–9`, `Shift+J` / `Shift+K`, `/` search, and `Ctrl+K` Command Palette; resume past work in searchable **Old Sessions** and auto-saved **Workspaces**. The host stays alive in the background when you close the view.
- **Lowest-latency phone control over real cellular networks:**
  - **`mantis-udp-v1`**: Peer-to-peer UDP with NAT traversal and automatic encrypted relay fallback—no SSH hangs when switching Wi-Fi to 5G.
  - **`terminal-dict-v1`**: Custom preset-dictionary raw DEFLATE compression tuned for ANSI escape sequences and streaming agent output.
  - **Versioned line sync**: Mosh-style line-level state sync that keeps instant local touch scrollback on your phone and mirrors fullscreen Claude Code and Codex TUIs cleanly.
  - **End-to-end encrypted (`X25519` + `ChaCha20-Poly1305` / pinned TLS)**: Single-use 256-bit QR pairing secret—even the fallback relay sees only ciphertext.
- **Full computer control when you step away:** Paired sessions include Remote Terminal, Remote Desktop, and real Chrome **Agent Browser** automation without stealing focus.

---

## Install (Free · No Account)

### Guided installers (recommended)
- **Windows:** [tmantis-setup.exe](https://tmantis.com/downloads/tmantis-setup.exe)
- **Linux (Debian / Ubuntu):** [tmantis-setup-amd64.deb](https://tmantis.com/downloads/tmantis-setup-amd64.deb)
- **Android companion app:** [tmantis-android.apk](https://tmantis.com/downloads/tmantis-android.apk)
- **Full setup & iOS status:** [tmantis.com/download](https://tmantis.com/download/)

### Verified CLI install (`v0.1.89`)

**Linux / WSL / macOS:**
```sh
curl -fsSLo tmantis.sh https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.89/install.sh && echo '4a4e06262f3b6833ebb83e68da22600efa0bc4001e47ff8dcaf3dd7bbdbe3246  tmantis.sh' | sh -c 'command -v sha256sum >/dev/null && exec sha256sum -c || exec shasum -a 256 -c' && sh ./tmantis.sh && export PATH="$HOME/.local/bin:$PATH"
```

**Windows (PowerShell / CMD):**
```powershell
powershell.exe -NoProfile -Command "Set-Variable ErrorActionPreference Stop; [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocolType::Tls12; Set-Variable p (Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString() + '.ps1')); try { Invoke-WebRequest -UseBasicParsing -MaximumRedirection 2 -TimeoutSec 30 -Uri https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.89/install.ps1 -OutFile (Get-Variable p -ValueOnly); if ((Get-FileHash -LiteralPath (Get-Variable p -ValueOnly) -Algorithm SHA256).Hash -ne 'e96a95cf43a3aff6962119b6ed9b7c9a8675aa652f865d4c97706cc302ab7615') { throw 'Installer checksum mismatch' }; & (Get-Variable p -ValueOnly) | Tee-Object -Variable installed } finally { Remove-Item -LiteralPath (Get-Variable p -ValueOnly) -Force -ErrorAction SilentlyContinue }"
```

Then run `tmantis` and scan the pairing QR code with your phone.

---

## Distribution & Transparency

- **This repository hosts public signed TMANTIS release binaries, inspectable install scripts (`install.sh`, `install.ps1`), detached Ed25519/RSA signatures (`.sig`), SHA-256 manifests, and the optional sanitized [Workflow & Skills Bundle](https://github.com/mantis-caleb/tmantis-releases/releases/tag/workflow-latest).**
- TMANTIS CLI and mobile apps are free, zero-account proprietary binary distributions (core source repository is private).
- The companion browser automation stack is open source at [CalebDane7/agent-browser](https://github.com/CalebDane7/agent-browser).
- Questions or bug reports: [support@fork.me](mailto:support@fork.me) · [tmantis.com/support](https://tmantis.com/support/)
