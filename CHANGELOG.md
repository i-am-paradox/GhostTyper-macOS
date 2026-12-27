# Changelog

## v1.1.1
- **Safer Cancellation & Window-Level Output Gate:** Per-run cancellation (`OutputGate`) and AX focused-window validation (`TypingDestination`) ensure `Esc` and focus changes immediately stop pending typing output, with balanced `keyDown`/`keyUp` pairs and PID-targeted event delivery (`CGEvent.postToPid`).
- **No Speculative Forward Deletes:** Plain Auto-Playback no longer sends speculative Forward Delete keystrokes; Code Mode removes closing delimiters only when Accessibility confirms a newly inserted pair in the same focused editor.
- **Privacy & Snippet Queue Fixes:** Menu clipboard preview is now opt-in (off by default); Auto-Clear only clears an unchanged clipboard-origin snippet after the last item; `Next`/`Previous` snippet index persists properly on resume.
- **Read-Only Audio & Verified Mic Toggle:** GhostTyper no longer modifies shared **BlackHole 2ch** device mute/volume settings; the microphone mute shortcut verifies device UID, per-channel readback, and rolls back on failure.
- **Public AX Window Pinning & Stability:** Removed private window-ID symbol usage in favor of public Accessibility frame matching, drops ambiguous click forwards, cleans up failed pin sessions, registers missing global hotkeys (`⌃⌥⌘N`, `⌃⌥⌘F`, `⌃⌥⌘P`, `⌃⌥G`) with conflict warnings, removes idle `latencyCritical` power assertions, and passes `86` core + `68` regression offline tests.
- **Third-Party Sound Pack Attribution:** Updated bundled audio attribution for Mechvibes built-in packs (CC BY 4.0) and `tplai/kbsim` (MIT) in [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt).

## v1.1.0
- **Always-On-Top Window Pinning (`Option + Cmd + P`):** Pin GhostTyper windows natively or keep external windows floating above full-size workspaces with 1-click handover into the real window.
- **Universal Live Mechanical Sound (`Option + Cmd + S`):** Global keyDown/keyUp mechanical switch audio across all macOS apps with VSync floating Ghost indicator and GhostTyper hotkey muting.
- **Studio 48kHz Switch Packs + Creamy Ink:** 5 calibrated acoustic profiles (`Creamy Ink`, `Thocky`, `Clicky`, `Tactile`, `Natural`) with PeakLimiter DSP.
- **Exclusive OBS Audio Routing:** Direct exclusive audio routing to **BlackHole 2ch** so streams hear mechanical switches cleanly.
- **IDE Precision Engine (`Option + Cmd + C`):** Full VS Code / Monaco / LeetCode accuracy for Python, C++, JS/TS, and HTML/CSS (lexical auto-close mask, smart Shift+Tab dedents, Column-1 Selection Guard, and strict 1:1 mode).

## v1.0.0
- Initial macOS menu-bar release with Interactive Ghost Mode, Humanized Auto-Playback, optional HUD, and Mechanical Switch Audio.
