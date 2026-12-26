# TMANTIS (`v0.1.108`)

Free native Rust CLI host (`mantis-host`) for Windows, Linux, WSL, and macOS ([tmantis.com](https://tmantis.com/)). Runs Claude Code, Codex CLI, Antigravity, local Qwen 4, and shells in a real terminal. No wrapper bloat or account.

- **Organized CLI:** Auto project titles, live working lines, saved Workspaces, Old Sessions, `1-9` / `Shift+J` / `Shift+K` / `/` / `Ctrl+K` hotkeys.
- **Direct UDP (`mantis-udp-v1`):** `terminal-dict-v1` compression, 10 ms LAN RTT, automatic encrypted relay fallback.
- **One-QR E2E security:** Pinned TLS / `ChaCha20-Poly1305`. No VPN, Tailscale, SSH, or port forwarding.
- **Phone control:** Terminals, Remote Desktop, real Chrome Agent Browser. Android live now, iOS coming soon.

**Pages:** [AI Remote Terminal](https://tmantis.com/remote-terminal/) · [Claude Code Remote](https://tmantis.com/claude-code-remote/) · [Download & Setup](https://tmantis.com/download/) · [Agent Browser](https://tmantis.com/agent-browser/)

---

## Install (Free · No Account)

### Guided installers (recommended)
- **Windows:** [tmantis-setup.exe](https://tmantis.com/downloads/tmantis-setup.exe)
- **Linux (Debian / Ubuntu):** [tmantis-setup-amd64.deb](https://tmantis.com/downloads/tmantis-setup-amd64.deb)
- **Android companion app:** [tmantis-android.apk](https://tmantis.com/downloads/tmantis-android.apk)
- **Full setup & iOS status:** [tmantis.com/download](https://tmantis.com/download/)

### Verified CLI install (`v0.1.108`)

**Linux / WSL / macOS:**
```sh
curl -fsSLo tmantis.sh https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.108/install.sh && echo 'df1d77267717ab1a2b50f7dc1bff22a12fe97b7df307611517874536e535a637  tmantis.sh' | sh -c 'command -v sha256sum >/dev/null && exec sha256sum -c || exec shasum -a 256 -c' && sh ./tmantis.sh && export PATH="$HOME/.local/bin:$PATH"
```

**Windows (PowerShell):**
```powershell
powershell.exe -NoProfile -Command "Set-Variable ErrorActionPreference Stop; [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12; Set-Variable p (Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString() + '.ps1')); try { Invoke-WebRequest -UseBasicParsing -MaximumRedirection 2 -TimeoutSec 30 -Uri https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.108/install.ps1 -OutFile (Get-Variable p -ValueOnly); if ((Get-FileHash -LiteralPath (Get-Variable p -ValueOnly) -Algorithm SHA256).Hash -ne 'e1c6ddc86a992f5e16449e0634a3133aeb2480ac052af134a8d41a106ec2c26d') { throw 'Installer checksum mismatch' }; & (Get-Variable p -ValueOnly) } finally { Remove-Item -LiteralPath (Get-Variable p -ValueOnly) -Force -ErrorAction SilentlyContinue }"
```

Then run `tmantis` and scan the QR code from the phone app.
