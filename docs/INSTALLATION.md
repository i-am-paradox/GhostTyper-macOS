# Installation & Setup Guide

## 1. Download & Install

1. Download **`GhostTyper-v1.1.0-macOS.dmg`** from the [Latest Release](https://github.com/i-am-paradox/GhostTyper-macOS/releases/latest).
2. Double-click the `.dmg` file and drag **GhostTyper.app** into your **Applications** folder.
3. Optional checksum verification in Terminal:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```

---

## 2. First Launch (macOS Gatekeeper)

Because GhostTyper is distributed directly on GitHub rather than through the Mac App Store:

1. Open **GhostTyper** from `/Applications`.
2. If macOS displays *"GhostTyper cannot be opened because the developer cannot be verified"* (or *"Apple could not verify..."*):
   - Open **System Settings → Privacy & Security**
   - Scroll to the **Security** section at the bottom and click **Open Anyway** next to *GhostTyper*.
   - Alternatively, clear the download quarantine flag via Terminal:
     ```bash
     xattr -cr /Applications/GhostTyper.app
     ```
3. GhostTyper will appear in your **top macOS menu bar** (there is no Dock icon).

---

## 3. Required & Optional macOS Permissions

### A. Accessibility *(Required for Typing & Sound)*
Needed so GhostTyper can read keystrokes in Ghost/Universal Sound modes and inject clean keystrokes into your active editor:
1. Open **System Settings → Privacy & Security → Accessibility**.
2. Toggle **GhostTyper** **ON**.
3. If already listed from an older build, remove (`-`) and re-add GhostTyper, then quit & reopen the app.

### B. Screen & System Audio Recording *(Optional — Only for External Window Pinning)*
Only needed if you use **`Option + Cmd + P`** to pin **external app windows** (e.g., Chrome, Notes, Chess) above other apps.
- On modern macOS (SIP enabled), third-party apps must use `ScreenCaptureKit` to float external app windows above maximized windows.
- GhostTyper **never saves, records, or transmits any screen frames** — pixels stay strictly in local GPU memory while pinned.
- GhostTyper's own windows (**Settings** and **Type Text**) float natively without needing this permission.

---

## Troubleshooting

- **Hotkeys not responding:** Make sure **Accessibility** permission is enabled for GhostTyper and relaunch from `/Applications`.
- **No sound in Universal Sound (`Option + Cmd + S`):** Check that **Mechanical Switch Audio** is turned on, volume is > 10%, and **OBS Only (BlackHole 2ch)** is unchecked if you want to hear sound on your own speakers/headphones.
- **Need help?** [Open a Discussion](https://github.com/i-am-paradox/GhostTyper-macOS/discussions) or [File an Issue](https://github.com/i-am-paradox/GhostTyper-macOS/issues/new?template=bug_report.yml).
