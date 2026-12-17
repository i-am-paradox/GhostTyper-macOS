# OBS & Live Streamer Setup Guide

GhostTyper is built from the ground up to keep your stream clean, audible, and distraction-free.

---

## 1. Exclusive OBS Mechanical Switch Audio (BlackHole 2ch)

Want your stream / OBS viewers to hear crisp mechanical switch clicks (`Creamy Ink`, `Thocky`, `Clicky`, etc.) while keeping your own headphones completely silent?

1. Install **[BlackHole 2ch](https://existential.audio/blackhole/)** (free virtual audio driver for macOS).
2. In GhostTyper's menu bar or Settings, enable **Stream Only to OBS (BlackHole 2ch)**.
3. In **OBS Studio**:
   - Add an **Audio Input Capture** source and select **BlackHole 2ch**.
   - Adjust the OBS mixer level independently (GhostTyper routes calibrated 48kHz audio directly into BlackHole 2ch with PeakLimiter protection).
4. Turn **Universal Sound (`Option + Cmd + S`)** ON — your stream hears authentic keyDown + keyUp acoustics across every app while your local speakers remain quiet.

---

## 2. Invisible Stream HUD & Floating Ghost (`sharingType = .none`)

- GhostTyper's **Countdown HUD**, **Stealth Mini-HUD** (3px top progress bar), and **Universal Sound Floating Ghost** all use macOS `sharingType = .none`.
- **You see them on your display; OBS, QuickTime, Zoom, and Screen Recordings do not.**

---

## 3. Target Window Lock (Leak Prevention)

Enable **Target Window Lock** in the menu bar or Settings (`Cmd + ,`):
- GhostTyper remembers the active window PID when you trigger Ghost Mode (`Option + Cmd + G` or `Option + Cmd + C`).
- If you click away to **Discord, OBS, Telegram, or Chrome** to check chat, physical keystrokes pass through normally so buffered code never leaks into chat.
- Click back into your editor and continue tapping seamlessly.
