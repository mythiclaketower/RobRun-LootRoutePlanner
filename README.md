# 🗺️ RobRun-LootRoutePlanner

<div align="center">

### A C++20 external desktop district route planner, loot density visualizer, and wipe countdown timer built for RobRun sessions on Windows 10 & 11.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-LootRoutePlanner" src="https://i.postimg.cc/DZTbvFh3/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-LootRoute.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--LOOTROUTE.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-LootRoute.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-LootRoute.zip"><b>Direct Download: RobRun-LootRoute.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Knowing the fastest solo farming loops, safe spawns, and Fence extraction paths in Looty Bay maximizes cash per run. LootRoutePlanner provides a zero-hook desktop companion map and wipe timer. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Never hooks or reads game process memory.** Runs as a standalone second-monitor or hotkey-toggled desktop route planner with district density tiers, extraction timers, and custom `.toml` waypoints.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 / Vulkan 1.2 | DirectX 12 / Vulkan 1.3 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 60 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Pin on a second monitor or toggle via `F1` in Borderless Windowed mode.** Because `RobRun-LootRoute.exe` never attaches to `robrun.exe`, anti-cheat compatibility stays 100% intact.

## Quick start

1. **Grab** the newest `RobRun-LootRoute.zip` from [Releases](../../releases/latest/download/RobRun-LootRoute.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-LootRoute`. Avoid spaces and special characters.
3. **Verify Windows 10/11 x64 runtime** — keep your GPU and OS drivers current.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-LootRoute.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-LootRoute.exe`.

```text
RobRun-LootRoutePlanner/
├── RobRun-LootRoute.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── downtown.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/downtown.toml`:

```toml
[planner]
default_district  = "downtown_vaults"
show_wipe_timer   = true
alert_before_sec  = 120

[window]
always_on_top     = false
toggle_hotkey     = "F1"

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle overlay / status | `F1` | Tray Menu -> Status |
| Export diagnostic snapshot | `F12` | Save JSON/LOG Report |
| Refresh active telemetry | `F5` | Re-scan System State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-LootRoute.zip`) before running `RobRun-LootRoute.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when applying system-wide registry, network adapter, or process affinity rules.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset display, power, or network policies back to defaults.
- Re-launch `RobRun-LootRoute.exe` and apply your `config/profiles/downtown.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-LootRoute.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    TOML[District Waypoint TOML] --> CORE[C++20 Route Graph Engine]
    TMR[UTC Wipe Cycle Clock] --> CORE
    CORE --> UI[Hardware-Accelerated Map Canvas]
    UI --> EXP[Custom Route JSON Export]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | Win32 telemetry, hardware & registry inspection |
| `render/` | Low-overhead status UI & layered overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 runtime core and CI builds
- [x] RobRun `config/profiles/downtown.toml` preset profile
- [x] Automatic backup snapshot before applying system changes
- [x] 1-click rollback to stock Windows defaults
- [ ] Expanded multi-monitor & handheld PC profile presets
- [ ] Automated post-Windows-Update verification check

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-route-v1.3`),
- CPU, GPU, and Windows 10/11 build version,
- your `config/profiles/downtown.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 & DirectX Documentation](https://learn.microsoft.com/en-us/windows/win32/)** — Windows system, graphics, and networking APIs
- **[Khronos Vulkan & ImGui](https://www.vulkan.org/)** — Hardware-accelerated overlay and telemetry rendering

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
