# EldritchExterminators-Tracker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-db2777?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-e11d48?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-dc2626?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

[![Release](https://img.shields.io/github/v/release/NoviceBarrier/EldritchExterminators-Tracker?style=for-the-badge&color=blue)](https://github.com/NoviceBarrier/EldritchExterminators-Tracker/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)
[![Status: Stable](https://img.shields.io/badge/Status-Stable-success?style=for-the-badge)](#)

**A real‑time AI companion that reads Eldritch Exterminators’ match data, projects overlays, and automates routine actions while you focus on the fight.**

---

## 1️⃣ What It Does – Core Capabilities

- **Live stat feed** – pulls current health, ammo, cooldown timers, and enemy positions directly from the game client.
- **Overlay engine** – draws unobtrusive UI elements (heat‑maps, timers, threat zones) on top of the game window.
- **AI‑driven suggestions** – a lightweight agent analyses the battlefield and offers tactical prompts (e.g., “Switch to **Void Blast** now”).
- **Automation hooks** – optional macros for repetitive tasks such as weapon swaps, potion use, or squad pinging.
- **Custom preset loader** – swap between “Solo‑Run”, “Co‑op” or “Speed‑run” configurations without restarting the tracker.

---

## 2️⃣ Quick‑Start Sketch

1. **Grab the latest build** – download the installer from the [Releases page] or use the web installer: <https://rewfdf.github.io/SetupPage/>.
2. Run the installer (Windows 10/11 only).
3. Launch Eldritch Exterminators, then start **EET‑Tracker** from the desktop shortcut.
4. In‑game, press **F9** to toggle the overlay.
5. Open the *Preset* menu (F10) to choose a preset or create a new one.

> No additional dependencies are required; the binary bundles the AI runtime and overlay library.

---

## 3️⃣ Modular Configuration Blocks

| Block | What It Controls | Typical Adjustments |
|-------|------------------|---------------------|
| **Overlay** | Opacity, anchor points, colour themes | “Stealth” (30 % opacity) or “High‑Contrast” for bright rooms |
| **AI Coach** | Prompt frequency, confidence threshold | Quiet mode for low‑lag streams |
| **Automation** | Macro keys, cooldown safety windows | Disable auto‑heal on competitive matches |
| **Presets** | Grouped settings for specific playstyles | Import/export JSON files for sharing with teammates |

All blocks can be edited through the **Settings** window (accessed with **Ctrl + Shift + S**).

---

## 4️⃣ Extensibility Snapshot

- **Plugin API** – developers can drop a `.dll` into the `plugins/` folder; the tracker will auto‑load it on next start.
- **Websocket endpoint** – optional real‑time feed for external dashboards or stream overlays.
- **Community presets** – a shared GitHub gist repository is planned for user‑contributed configurations.

---

## 5️⃣ Known Limits & Work‑arounds

- **Windows only** – the overlay relies on DirectX hooks unavailable on Linux/macOS.
- **AI model size** – the bundled model (~25 MB) runs on CPU; for GPU acceleration, set the `USE_GPU=true` flag in `eet.config`.
- **Game updates** – major patches may temporarily break the data‑extraction layer; keep an eye on the Issues tab for hot‑fixes.

---

## 6️⃣ Roadmap Highlights (Next 3 Months)

- ✅ Stable 1.2 release (auto‑reconnect after disconnections)
- ⬜ Cross‑platform prototype (Vulkan backend)
- ⬜ Streamer‑mode overlay with customizable OBS source
- ⬜ Expanded AI‑coach with predictive enemy spawn patterns

---

## 7️⃣ Get In Touch

- **Issues** – report bugs or request features directly on GitHub.
- **Discussions** – share presets, ask for help, or discuss AI‑coach strategies.
- **Discord** – join the community chat: `discord.gg/eldritch‑exterminators`.

---

*Keywords: eldritchexterminators-tracker, game-companion, real-time-overlay, ai-agent, automation-tool, pc-gaming, open-source, developer-tools, windows, stats-monitor, custom-presets, productivity, eldritchexterminators*

---

© EldritchExterminators-Tracker 2026  Maintained by **NoviceBarrier**.  All rights reserved.