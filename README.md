# TMANTIS (`v0.1.110`)

Free native Rust CLI host (`mantis-host`) for Windows, Linux, WSL, and macOS ([tmantis.com](https://tmantis.com/)). Runs Claude Code, Codex CLI, Antigravity, local Qwen 4, and shells in a real terminal. No wrapper bloat or account.

- **Organized CLI:** Auto project titles, live working lines, saved Workspaces, Old Sessions, `1-9` / `Shift+J` / `Shift+K` / `/` / `Ctrl+K` hotkeys.
- **Direct UDP (`mantis-udp-v1`):** `terminal-dict-v1` compression, 10 ms LAN RTT, automatic encrypted relay fallback.
- **One-QR E2E security:** Pinned TLS / `ChaCha20-Poly1305`. No VPN, Tailscale, SSH, or port forwarding.
- **Phone control:** Terminals, Remote Desktop, real Chrome Agent Browser. Android live now, iOS coming soon.

**Pages:** [AI Remote Terminal](https://tmantis.com/) · [Claude Code Remote](https://tmantis.com/claude-code-remote/) · [Agent Browser](https://tmantis.com/agent-browser/) · [Workflow & 114 Skills](https://tmantis.com/workflow/) · [Download & Setup](https://tmantis.com/app) · [Security Proof & Reviews](https://tmantis.com/reviews/) · [Free tmux Mobile Config Tool](https://tmantis.com/tools/tmux-mobile-config/) · [About](https://tmantis.com/about/)

---

## Install (Free · No Account)

### Guided installers (recommended)
- **Windows:** [tmantis-setup.exe](https://tmantis.com/downloads/tmantis-setup.exe)
- **Linux (Debian / Ubuntu):** [tmantis-setup-amd64.deb](https://tmantis.com/downloads/tmantis-setup-amd64.deb)
- **Android companion app:** [tmantis-android.apk](https://tmantis.com/downloads/tmantis-android.apk)
- **Full setup & iOS status:** [tmantis.com/download](https://tmantis.com/download/)

### Verified CLI install (`v0.1.110`)

**Linux / WSL / macOS:**
```sh
curl -fsSLo tmantis.sh https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.110/install.sh && echo '02723a14999049b1f9a3a67f2fd2b3a252c80ed1937ee686346947e1ee651ed7  tmantis.sh' | sh -c 'command -v sha256sum >/dev/null && exec sha256sum -c || exec shasum -a 256 -c' && sh ./tmantis.sh && export PATH="$HOME/.local/bin:$PATH"
```

**Windows (PowerShell):**
```powershell
powershell.exe -NoProfile -Command "Set-Variable ErrorActionPreference Stop; [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12; Set-Variable p (Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString() + '.ps1')); try { Invoke-WebRequest -UseBasicParsing -MaximumRedirection 2 -TimeoutSec 30 -Uri https://github.com/mantis-caleb/tmantis-releases/releases/download/v0.1.110/install.ps1 -OutFile (Get-Variable p -ValueOnly); if ((Get-FileHash -LiteralPath (Get-Variable p -ValueOnly) -Algorithm SHA256).Hash -ne '09e62458716b69281d221716ef8aa9a1cb599e0eccb96ed19ffb016045cdd765') { throw 'Installer checksum mismatch' }; & (Get-Variable p -ValueOnly) } finally { Remove-Item -LiteralPath (Get-Variable p -ValueOnly) -Force -ErrorAction SilentlyContinue }"
```

Then run `tmantis` and scan the QR code from the phone app.
