<div align="center">

# Volcano — #1 Lua Executor for Roblox (2026)!

**Free, open source, no installer. Opens with `Insert`.**

![Version](https://img.shields.io/badge/version-4.2.7-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20iOS%20%7C%20Android-supported-1c1c1c?style=flat-square)
![Roblox](https://img.shields.io/badge/Roblox-supported-4a8c5a?style=flat-square)
![Scripts](https://img.shields.io/badge/scripts-40%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://cheat4heaven.net/sosihui/volcano" rel="nofollow">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" width="300" alt="Download Volcano — Lua Injector for Roblox" style="max-width: 100%;">
</a>
</p>

---

<p align="center">
  <img alt="Volcano Lua Injector for Roblox — overlay with script library and console" width="900" src="https://github.com/user-attachments/assets/747cad76-131c-4fc2-b59d-3d9cce786dea" />
  <br>
  <sub>menu — Roblox script library, live console and per-script toggles at a glance</sub>
</p>

---

## What it does

Roblox experiences run on a sandboxed Lua layer, and that sandbox is the whole point — a game should only execute what its developer shipped. **Volcano** is a lightweight Lua injector for Roblox that attaches to the client's script runtime and gives you a real console: load your own Roblox scripts, inspect the environment, and run utilities without touching the base game's memory, files, or the Roblox engine itself.

The obvious brute-force answer is a wall of preloaded "auto-win" Roblox scripts, and that is the wrong pick — most of them are obfuscated, badly written, and get flagged on sight. A clean injector with a readable Roblox script library, a real console, and per-script toggles keeps your Roblox environment intact while giving you room to actually learn what you are running.

Volcano runs natively on **Windows, macOS, iOS and Android**, so the same Roblox workflow follows you across desktop and mobile — one script library, one console, one hotkey layer, regardless of which Roblox client you are on.

## Features

| Option | Hotkey | What it does |
|---|---|---|
| Roblox script library | `F1` | Browse and load bundled Roblox Lua scripts |
| Console | `F2` | Live output, errors and `print` capture from the Roblox client |
| Attach / detach | `F3` | Connect to the current Roblox client |
| Multi-instance | `F4` | Run Roblox scripts across open clients |
| Library path | slider | Custom Roblox script folder, default `%appdata%\Volcano\scripts` |
| Console opacity | slider | `0%`–`100%` — softer overlay for long Roblox sessions |
| Auto-execute | `F5` | Run a chosen Roblox script on attach |
| Script editor | `F10` | Edit and save `.lua` files in-app |
| Hide overlay | `F11` | For Roblox screenshots and recordings |
| UI scale | slider | `80%`–`140%` for different Roblox resolutions |

<sub>Tags — **`safe`**: runs only the Roblox script you point it at · **`library`**: bundled Roblox scripts you can read · **`persist`**: writes files to disk · **`bind`**: ties actions to hotkeys · **`EA`**: early-access modules · **`comfort`**: accessibility, changes nothing. Anything tagged `library` or `persist` ships disabled until you enable it.</sub>

## Hotkeys

`Insert` opens the overlay · `End` resets everything · `F1`–`F12` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> [!TIP]
> Start with **Console on**, **Roblox script library on**, and **Auto-execute off**. That combination gives you a working Roblox environment to test scripts yourself without anything running behind your back.

> Scripts tagged `persist` write files that a Roblox client update can invalidate. Back up your `scripts` folder before experimenting.

## FAQ

<details>
<summary>Will I get banned?</summary>
**Possibly.** Roblox runs Hyperion (Byfron) on the client, monitors injection, and issues permanent bans for script execution. Volcano does not claim to be undetectable — it is a development and learning tool for Roblox, not a promise of safety.
</details>

<details>
<summary>Does it work on macOS, iOS and Android?</summary>
Yes. Volcano ships native builds for **Windows, macOS, iOS and Android**, so you can load Roblox Lua scripts on desktop and mobile alike. The attach path differs per platform, but the script library, console and hotkey layer are the same.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Any tool that attaches to a running Roblox client gets flagged by heuristic scanners on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Roblox scripts stopped working after an update.</summary>
Roblox patches its script runtime and its anti-cheat independently of your build. Some scripts break, some keep working. Check the Releases page for a Volcano build matching your Roblox client version.
</details>

<details>
<summary>Can I write my own Roblox scripts?</summary>
Yes. The editor (`F10`) saves plain `.lua` files to your library folder, and the console shows Roblox client output in real time. Nothing is uploaded anywhere.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Roblox client not found" | Launch Roblox and join an experience first, then attach Volcano. |
| Console stays empty | The Roblox client only exposes output inside a live session. Join an experience first. |
| Overlay closes on its own | Roblox anti-cheat is interfering. Relaunch the client and attach before joining. |
| Roblox scripts vanished after an update | Your library folder was reset. Restore from backup. |
| Roblox client crashes on attach | Build mismatch. Wait for a Volcano release matching the current Roblox client version. |

## Reporting a problem

[Open an issue](../../issues) with your **exact Roblox client version** — that matters more than everything else combined — plus your platform (Windows, macOS, iOS or Android), where you were in the Roblox client, and which single option misbehaved.

## Changelog

**v4.2.7** — 2026-11-28 — Roblox script editor stability pass. Fixed console losing `print` output after a Roblox client reconnect, and resolved a macOS attach race on first launch. UI scale now persists per device. No API changes.

**v4.1.0** — 2026-10-14 — iOS and Android builds moved out of preview. Native touch-friendly overlay, per-script toggles bound to screen gestures. Roblox script library now syncs across desktop and mobile via your local folder.

**v3.6.2** — 2026-08-22 — New Roblox script editor (`F10`) with syntax highlighting and save-in-place. Console gains error filtering and `print` capture from the Roblox client. Multi-instance support for desktop clients.

**v3.0.0** — 2026-06-09 — Console and script library split into separate modules, both enabled by default. Hotkey layer rewritten and fully rebindable. Added auto-execute on attach, disabled by default.

**v2.4.1** — 2026-03-30 — macOS build stabilized. Library path is now configurable, and scripts tagged `persist` warn before writing. Fixed overlay grabbing focus from the Roblox client on join.

**v2.0.0** — 2026-01-18 — First public Roblox release. Script library, console, attach/detach and multi-instance across Windows and macOS. 40+ options across Injector, Scripts, Console and Misc.

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with Roblox Corporation or any of its subsidiaries. Roblox and all related names and assets belong to their respective owners. Attaching to a running Roblox client carries risk of crashes, data loss and permanent account or hardware bans — back up first, use at your own risk. MIT licensed.</sub>
</div>
