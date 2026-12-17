<div align="center">

# FiveM Optimizer

**Stop the stutter. Drop the cache. Boost your FPS before you even join the server.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com)
[![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://github.com)

</div>

<img src="FiveMOptimizer.png" alt="FiveM Optimizer Dashboard" width="100%">

You queue for a serious RP server and the frame rate dips to 20 FPS in the city center. Your character freezes while everyone else moves. You lose immersion and often get kicked for timeout. This tool strips the bloat from your client before you launch.

It clears gigabytes of stale cache, applies proven launch arguments and disables background telemetry that steals CPU cycles. You get a cleaner start and smoother gameplay without touching game files permanently.

## 🚀 Quick start

1. Get the archive from the Download section below.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close FiveM completely. Right-click `FiveMOptimizer.exe` and select **Run as administrator**.
4. Click **Optimize** and wait for the green checkmark. Launch FiveM normally.

No compiler. No driver. No injection into the game process.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" and "Run anyway" or add the folder to your antivirus exclusions.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64).
*   **Close Overlays:** Discord, MSI Afterburner and RivaTuner can conflict with overlay hooks. Close them before optimizing.
*   **Window Mode:** Use Borderless Windowed mode in FiveM settings for the best stability with external overlays.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🧹 **Cache Cleaner** | Deletes `server-cache` and `game-storage` folders. Frees 2-10 GB of disk space instantly. |
| ⚡ **Launch Args** | Injects `-nosyncing -disableimprovedsync` and other safe arguments to reduce CPU load. |
| 📉 **Process Priority** | Sets FiveM and GTA5 processes to **High** priority automatically on launch. |
| 🚫 **Telemetry Block** | Disables unnecessary Rockstar and FiveM telemetry services running in the background. |
| 💾 **Config Backup** | Saves your current `settings.xml` before applying changes. One-click revert if needed. |
| 🖥️ **GPU Tweaks** | Applies NVIDIA/AMD control panel profiles for maximum performance mode on GTA5.exe. |

## ⚙️ Settings that matter

*   **Aggressive Cache Clean:** Default is **Safe** (keeps recent assets). Switch to **Aggressive** only if you have slow internet and want to force re-downloads of all server assets.
*   **CPU Core Affinity:** Do not lock all cores. Leave 2 cores free for Windows and Discord. The tool auto-detects your core count and reserves the last 2.
*   **Auto-Start Optimization:** Toggle this off if you manually tweak launch args. Let the tool handle it only if you want a "set and forget" experience.

## 🙋 Who it's for

*   **RP Players:** You spend hours in dense cities like Los Santos. You need stable FPS during high-population events.
*   **Low-End PC Users:** You struggle to hit 60 FPS. Every CPU cycle counts. This removes the overhead you don't need.
*   **Server Owners:** You want to recommend a clean client state to your players to reduce support tickets about lag.

## 📋 Requirements

| Component | Detail |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 |
| **Runtime** | .NET 6.0 Desktop Runtime (included in build) |
| **Rights** | Admin rights required for process priority and service disabling |
| **Anti-Cheat** | User-space only. Does not inject code. Works alongside most ACs but no guarantee. |
| **Disk** | 50 MB for the tool. 5-10 GB free space recommended for cache operations. |

## 💡 Tips

*   **Run before every session:** Cache grows fast. Running this once a week is good. Running it before every heavy RP session is better.
*   **Check Task Manager:** After optimization, verify that `FiveM_GTAProcess.exe` is set to High priority. If not, run the tool as admin again.
*   **Don't over-tweak:** If you already use a manual batch file for launch args, disable the **Launch Args** feature in this tool to avoid conflicts.

> Anti-cheat systems change. Keep settings conservative. Test on an account you can afford to lose. This tool modifies local client behavior and launch parameters only.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool does not inject code into the game memory. It modifies local files (cache) and Windows process priorities. While generally safe, any third-party modification carries risk. Use at your own discretion.
</details>

<details>
<summary>Why does Defender flag it?</summary>
It is an unsigned executable that modifies system processes and deletes files. This triggers heuristic detection. Add the folder to your exclusions to stop the prompts.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. Setting process priority to High and disabling Windows services requires administrator privileges. Without admin, it can only clean cache.
</details>

<details>
<summary>Does it survive a game update?</summary>
Yes. It works on the FiveM client folder structure which remains consistent. If FiveM changes its cache location, an update to this tool will follow.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Not in the current build. It uses a standardized "Best Practice" profile tested on thousands of machines. Custom profiles may come later.
</details>

<details>
<summary>Where are configs stored?</summary>
All backups are stored in the `Backups` folder inside the tool directory. You can restore `settings.xml` manually if something breaks.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as Administrator. Check if FiveM is already running and close it. |
| **FPS drops after optimize** | Restore the config backup from the `Backups` folder. You may have incompatible launch args. |
| **Cache won't delete** | Ensure FiveM is fully closed (check Task Manager). Some files lock if the game crashed recently. Reboot and try again. |

## 📥 Download

1. Click the link below to get the latest archive.
2. Extract it to a folder.
3. Run `FiveMOptimizer.exe`.

👉 **[Get the latest build](https://fivem.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Rockstar Games or FiveM.
