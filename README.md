<div align="center">

# GhostTyper for macOS

**Human-Plausible Ghost Keyboard · Studio Mechanical Switch Audio · Always-On-Top Window Pinning**

[![Download Latest Release](https://img.shields.io/badge/Download-v1.1.1%20macOS-2ea44f?style=for-the-badge&logo=apple)](https://github.com/i-am-paradox/GhostTyper-macOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-13.0%2B%20(Apple%20Silicon)-blue?style=for-the-badge)](#download--installation)
[![Issues](https://img.shields.io/github/issues/i-am-paradox/GhostTyper-macOS?style=for-the-badge)](https://github.com/i-am-paradox/GhostTyper-macOS/issues)
[![Discussions](https://img.shields.io/github/discussions/i-am-paradox/GhostTyper-macOS?style=for-the-badge)](https://github.com/i-am-paradox/GhostTyper-macOS/discussions)

<a href="https://pickmacapps.store/apps/ghosttyper?ref=badge" target="_blank" rel="noopener"><img src="https://pickmacapps.store/badge/featured-on-pickmacapps.svg" alt="GhostTyper on PickMacApps" width="180"></a>

*A lightweight native macOS menu-bar utility for live coding demos, screencasts, mechanical keyboard acoustics, and multitasking workflows.*

</div>

---

## Why GhostTyper?

GhostTyper runs silently from your macOS menu bar (`LSUIElement`, no Dock clutter) and gives you three focused tools in one native Swift app:

1. **Interactive Ghost Typing (`Option + Cmd + G` / `Option + Cmd + C`)**
   - Load any text or code snippet in your clipboard, then **type freely on your physical keyboard** at your own speed — GhostTyper intercepts each tap and injects the exact next character 1:1.
   - Pause anytime to talk or switch apps, and resume right where you left off.
   - **Code Mode (`Option + Cmd + C`)** handles IDE auto-closing brackets (`{`, `(`, `[`, `"`, `'`, `` ` ``), HTML tags, and VS Code / LeetCode / Monaco indentation cleanly without duplicate closing braces or runaway spaces.
   - **Normal / Terminal Mode (`Option + Cmd + G`)** injects verbatim text/commands cleanly into Terminal, Notes, Slack, or browsers.

2. **Studio Mechanical Switch Audio (`Option + Cmd + S`)**
   - Play **48kHz studio-recorded mechanical keycap packs** (`Creamy Ink`, `Thocky`, `Clicky`, `Tactile`, `Natural`) globally across every app with split keyDown/keyUp physics and micro-pitch jitter (eliminating robotic repetition).
   - **Exclusive OBS Routing (BlackHole 2ch):** Send mechanical keyboard clicks *only* to your OBS/stream audio feed while keeping your own speakers/headphones silent.
   - **VSync Floating Ghost Indicator:** A subtle bottom indicator glides smoothly while you type (can be hidden before sharing sensitive screens).

3. **Always-On-Top Window Pinning (`Option + Cmd + P`)**
   - Keep reference windows, notes, or GhostTyper panels pinned above full-size windows without losing place when clicking behind them, with 1-click handover back into the real window.

4. **Hands-Free Humanized Auto-Playback (`Ctrl + Option + Cmd + T`)**
   - Pre-computes a log-normal human timing plan (QWERTY finger-travel transitions, bigram acceleration, fatigue curve, warm-up ramp, and optional realistic typos with backspace recovery) with an OBS-invisible countdown HUD.

---

## Download & Installation

1. Grab the latest installer from [**Releases**](https://github.com/i-am-paradox/GhostTyper-macOS/releases/latest):
   - **`GhostTyper-v1.1.1-macOS.dmg`** *(Recommended — drag `GhostTyper.app` into `Applications`)*
   - **`GhostTyper-v1.1.1-macOS.zip`**
2. Open **GhostTyper** from `/Applications`.
3. Grant **Accessibility** permission when prompted:
   *System Settings → Privacy & Security → Accessibility → enable GhostTyper*.

> **macOS Gatekeeper Notice (First Launch):** Since GhostTyper is distributed independently outside the Mac App Store, macOS may show *"unidentified developer"* on first open. See the [**2-step Installation Guide →**](docs/INSTALLATION.md) (`System Settings → Privacy & Security → Open Anyway`).

---

## Quick Shortcuts Reference

> **Mac Key Legend:** `⌥` = **Option (Alt)** · `⌘` = **Command (Cmd)** · `⌃` = **Control (Ctrl)** · `⇧` = **Shift**

| Feature | Shortcut | Plain Keys |
| --- | --- | --- |
| **Interactive Ghost (Normal / Terminal)** | `⌥⌘G` | `Option + Cmd + G` |
| **Interactive Ghost (Code / VS Code / LeetCode)** | `⌥⌘C` | `Option + Cmd + C` |
| **Universal Mechanical Switch Sound** | `⌥⌘S` | `Option + Cmd + S` |
| **Pin / Unpin Active Window on Top** | `⌥⌘P` | `Option + Cmd + P` |
| **Streamer Mic Mute / Live Toggle** | `⌥⌘I` | `Option + Cmd + I` |
| **Next / Previous Contest Snippet** | `⌥⌘]` / `⌥⌘[` | `Option + Cmd + ]` or `[` |
| **Hands-Free Auto-Playback** | `⌃⌥⌘T` | `Ctrl + Option + Cmd + T` |
| **Type Text Floating Pad** | `⌃⌥⌘N` | `Ctrl + Option + Cmd + N` |
| **Emergency Stop / Abort** | `Esc` or `⌃⌥⌘X` | `Escape` |

---

## Guides & Documentation

- [**Installation & Gatekeeper Setup Guide**](docs/INSTALLATION.md) — First-launch troubleshooting, Accessibility, and Window Pinning permissions.
- [**Shortcuts, Modes & Snippet Queue Guide**](docs/SHORTCUTS-AND-MODES.md) — Normal vs Code Mode, `// === NEXT ===` contest queues, and profiles.
- [**OBS & Streamer Audio Routing Guide**](docs/OBS-STREAMER-GUIDE.md) — BlackHole 2ch exclusive stream audio, Stealth HUD, and Target Window Lock.
- [**Changelog**](CHANGELOG.md) — Version history and release notes.
- [**Security & Privacy**](SECURITY.md) — Local-only execution guarantees and permission breakdown.
- [**Third-Party Sound Pack Licenses**](THIRD-PARTY-LICENSES.txt) — CC BY 4.0 (Mechvibes) and MIT (kbsim) attribution.

---

## Feedback, Bugs & Feature Suggestions

Your feedback shapes every release:

- **Found a bug?** [**Open a Bug Report**](https://github.com/i-am-paradox/GhostTyper-macOS/issues/new?template=bug_report.yml)
- **Have an idea or want a new switch pack / IDE fix?** [**Request a Feature**](https://github.com/i-am-paradox/GhostTyper-macOS/issues/new?template=feature_request.yml)
- **Questions, tips, or custom workflows?** [**Join GitHub Discussions**](https://github.com/i-am-paradox/GhostTyper-macOS/discussions)

---

<div align="center">

*GhostTyper source code is maintained privately. This repository serves as the official public distribution hub, documentation center, and community issue tracker.*

</div>
