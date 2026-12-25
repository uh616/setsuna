<div align="center">

<a href="https://6i6.lol/setsuna">
  <img src="assets/banner.png" alt="SETSUNA 刹那 — Obsidian Windows Task Manager" width="100%" />
</a>

<br /><br />

[![Website](https://img.shields.io/badge/6i6.lol-SETSUNA-050506?style=for-the-badge&labelColor=ff2222)](https://6i6.lol/setsuna)
[![Wiki](https://img.shields.io/badge/WIKI-MANUAL-050506?style=for-the-badge&labelColor=18181d)](https://6i6.lol/setsuna/wiki)
[![Version](https://img.shields.io/github/v/release/uh616/setsuna?style=for-the-badge&label=VERSION&color=ffffff&labelColor=18181d)](https://github.com/uh616/setsuna/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uh616/setsuna/total?style=for-the-badge&label=DOWNLOADS&color=ff2222&labelColor=18181d)](https://github.com/uh616/setsuna/releases)
[![Windows](https://img.shields.io/badge/WINDOWS-10%20%2F%2011%20x64-050506?style=for-the-badge&logo=windows11&logoColor=white&labelColor=18181d)](https://6i6.lol/setsuna)
[![Donate](https://img.shields.io/badge/DONATE-BOOSTY-ff2222?style=for-the-badge&labelColor=18181d)](https://boosty.to/6i6/donate)

<br />

<h3>
  <a href="https://6i6.lol/setsuna/SETSUNA.exe?v=1.2.5">⬇ Download SETSUNA.exe (6i6.lol CDN)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/uh616/setsuna/releases/latest">GitHub Releases</a>
  &nbsp;·&nbsp;
  <a href="https://6i6.lol/setsuna/wiki">Full Wiki (EN / RU)</a>
  &nbsp;·&nbsp;
  <a href="#support">Support / Donate</a>
</h3>

</div>

---

## 壱 · Interface

<div align="center">
  <img src="assets/preview-pulse.png" alt="SETSUNA Pulse Interface" width="100%" />
</div>

<br />

**SETSUNA (刹那 — "an instant")** is a native obsidian Task Manager and hardware telemetry hub built in **Rust + Tauri v2** for **Windows 10 / 11 (x64)**.  
Ships as a single portable **`SETSUNA.exe`** (~5.9 MB) with **`<30 ms`** tray wakeup, direct SHA-256 verified auto-updates from **[6i6.lol](https://6i6.lol/setsuna)**, full **English & Russian** UI, 4 Japanese pigment themes (`朱 Shu · 金 Kin · 藍 Ai · 墨 Sumi`), and **0% cloud telemetry**.

---

## 弐 · Architecture

<div align="center">
  <img src="assets/highlights.png" alt="SETSUNA Six Core Modules" width="100%" />
</div>

---

## 参 · SETSUNA vs Windows Task Manager

| Capability | SETSUNA 刹那 | Windows Task Manager |
| :--- | :---: | :---: |
| Instant tray wakeup (`<30 ms`) + live CPU/RAM mini-meter tray icon | **● Built-in** | — |
| Kernel-exact `NtQuerySystemInformation` process CPU & merged app grouping | **● Built-in** | Built-in |
| **Smart Auto-RAM Cleaner** (Mem Reduct / ISLC rules, Soft zero-stutter mode & fullscreen guard) | **● Built-in** | — |
| **CPU Auto-Balance** (ProBalance anti-stutter), **Game Profiles** & **SuperF4** (`Ctrl + Alt + F4`) | **● Built-in** | — |
| 1-click **Mute Process Audio**, **Block Internet (Firewall)** & **Shutdown / Sleep on Exit** | **● Built-in** | — |
| Live per-process **Network Speed (`↓ / ↑`)**, **Watch Process** sparklines & **VirusTotal API v3** | **● Built-in** | Partial |
| Driverless **Disk S.M.A.R.T. health & NVMe/SSD temperatures** + **Hidden Miner Idle Trap** | **● Built-in** | — |
| 30-day local SQLite load history with per-minute top process culprits | **● Built-in** | — *(60 sec)* |
| Live GPU temperature, wattage, fans, clocks, VRAM & NVENC/NVDEC (NVIDIA NVML) | **● Built-in** | — |
| Compact PDH-free hybrid CPU heatmap (`P-Cores` / `E-Cores`) | **● Built-in** | — |
| Smart script disambiguation (`python · server.py`, `ffmpeg · h264_nvenc`) & PE descriptions | **● Built-in** | — |
| 4 process views: Grouped (merged apps), Tree, 60 FPS Flat list & **Treemap** | **● Built-in** | — |
| **Drag & Drop** Pre-Launch **VirusTotal File Scanner** (70+ AVs, upload & Recycle Bin) + File Unlocker | **● Built-in** | — |
| Port lookup (`:8080`) & active TCP socket termination | **● Built-in** | — |
| 1-click Quick Rescue: Standby RAM purge, Windows Audio, Explorer & DNS | **● Built-in** | — |
| Customizable HUD overlay (Ghost transparent mode, VRAM, Watts, Net TX, Ping) | **● Built-in** | — |
| Full startup manager (7 Windows sources) + **Add any portable `.exe` to Startup** (incl. no-UAC Admin) | **● Built-in** | Partial |
| Reversible 1-click Task Manager replacement (`IFEO`) + silent elevated autostart | **● Built-in** | — |
| Direct SHA-256 auto-updates (`6i6.lol`) + opt-in local read-only MCP (`--mcp`) | **● Built-in** | — |

---

## 肆 · Quick Start

1. Download **`SETSUNA.exe`** from **[6i6.lol/setsuna](https://6i6.lol/setsuna)** or **[GitHub Releases](https://github.com/uh616/setsuna/releases/latest)**.
2. Move the binary to a permanent folder (e.g. `C:\Tools\SETSUNA\`) and run it.
3. *(Optional)* Open **System → Launch & Integration** and flip **Replace Built-In Windows Task Manager (IFEO)** — right-clicking the Taskbar → *Task Manager* and pressing `Ctrl + Shift + Esc` will instantly open SETSUNA (1-click rollback anytime; remember to toggle it off before moving or deleting `SETSUNA.exe`).

```text
SHA-256 (v1.2.5): 29a76fafe1982b5ee26ecf976527c9a50428dd14ca3d11e1422fe3770fd1d911
```

> **Windows SmartScreen:** Because SETSUNA is an independent build without a paid commercial EV code-signing certificate, Windows SmartScreen may show a warning on first launch. Click **More info → Run anyway**. Every release publishes its SHA-256 checksum on [6i6.lol/setsuna](https://6i6.lol/setsuna) and here in GitHub Releases.

---

## 伍 · Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`Ctrl + N`** | Create / run a new task (supports Browse & Run as Admin) |
| **`Ctrl + Shift + Esc`** | Instantly open SETSUNA *(when IFEO Task Manager swap is enabled)* |
| **`Ctrl + Shift + M`** | Toggle the floating obsidian telemetry HUD above games & apps |
| **`Ctrl + Alt + F4`** | **SuperF4** — instantly force-kill a frozen foreground game or app |
| **`Ctrl + K`** | Jump straight to Processes and focus the search bar |
| **`F1` / `?`** | Open the keyboard shortcuts cheat sheet |
| **`Esc`** | Close Process Inspector, context menu, or modal dialogs |

---

<a id="support"></a>

## 陸 · Support & Donate

SETSUNA is **100% free**, ad-free, and ships with zero telemetry. If it saves you time and you'd like to support ongoing updates:

- **Boosty:** [https://boosty.to/6i6/donate](https://boosty.to/6i6/donate)

| Currency | Network | Address |
| :--- | :--- | :--- |
| **BTC** | Bitcoin | `bc1qh5ut8uzajnllk0c3sgxpu0pd7v0gfm5hlsp7vf` |
| **LTC** | Litecoin | `LUw7eVZfJsUQC8eojaLdNf6cYAp7bxNVBU` |
| **ETH** | Ethereum | `0xF02ba2AD6C5048f476c44BcDc7CAD4507908077e` |
| **USDT** | TRC20 | `TCTLs8HpeL9N8p1v2vLMnYu3EfvGPx7ExB` |
| **GRAM** | TON | `UQD9YIV41jh77mMTrs6rvG0s0hOubfMqH6DfA6MfySKBixHI` |
| **USDT** | TON | `UQD9YIV41jh77mMTrs6rvG0s0hOubfMqH6DfA6MfySKBixHI` |

---

## 漆 · Links

- **Official Website & Direct Download:** [https://6i6.lol/setsuna](https://6i6.lol/setsuna)
- **Full Documentation / Wiki (EN & RU):** [https://6i6.lol/setsuna/wiki](https://6i6.lol/setsuna/wiki)
- **Author Telegram:** [t.me/solnechniyre6enok](https://t.me/solnechniyre6enok)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/uh616/setsuna/issues)

---

<div align="center">
  <sub>刹那 · 一瞬の制御 · © 2026 SETSUNA · <a href="https://6i6.lol">6i6.lol</a></sub>
</div>
