# Shortcuts, Modes & Multi-Snippet Queues

> **Mac Key Legend:** `⌥` = **Option (Alt)** · `⌘` = **Command (⌘)** · `⌃` = **Control (Ctrl)** · `⇧` = **Shift**

---

## Complete Hotkey Reference

| Action | Mac Shortcut | Plain Keys | Notes |
| --- | --- | --- | --- |
| Start / Pause Normal or Terminal Ghost | `⌥⌘G` | `Option + Cmd + G` | Verbatim 1:1 injection for Terminal, Notes, Slack, Docs |
| Start / Pause Code Ghost (IDE / Web) | `⌥⌘C` | `Option + Cmd + C` | Smart handling for VS Code, LeetCode, Monaco, Python, C++, HTML |
| Toggle Universal Mechanical Sound | `⌥⌘S` | `Option + Cmd + S` | Real switch acoustics across every macOS app |
| Pin / Unpin Active Window on Top | `⌥⌘P` | `Option + Cmd + P` | Keeps active window floating above other windows |
| Mute / Unmute Streamer Mic | `⌥⌘I` | `Option + Cmd + I` | Quick mic toggle while typing on stream |
| Next / Previous Snippet in Queue | `⌥⌘]` / `⌥⌘[` | `Option + Cmd + ]` or `[` | Cycle through multi-solution clipboards |
| Auto-Playback Clipboard | `⌃⌥⌘T` | `Ctrl + Option + Cmd + T` | Hands-free humanized playback with countdown |
| Open Type Text Floating Pad | `⌃⌥⌘N` | `Ctrl + Option + Cmd + N` | Paste & fire custom snippets without touching clipboard |
| Type from File | `⌃⌥⌘F` | `Ctrl + Option + Cmd + F` | Load any local source file directly into Ghost Mode |
| Preview Plan (Dry Run) | `⌃⌥⌘P` | `Ctrl + Option + Cmd + P` | Inspect estimated duration, WPM, and backspaces |
| Emergency Abort / Stop Typing | `Esc` or `⌃⌥⌘X` | `Escape` | Instantly stops Ghost/Auto-Playback and restores normal keyboard |
| Open Settings | `⌘,` | `Cmd + ,` | Available from the menu bar dropdown |

---

## Normal Mode (`⌥⌘G`) vs Code Mode (`⌥⌘C`)

### Normal / Terminal Mode (`Option + Cmd + G`)
- Injects every character, space, and newline **100% verbatim**.
- Ideal for **Terminal / iTerm2 / zsh**, **Apple Notes**, **Slack**, **Discord**, **ChatGPT**, and plain-text editors.
- Never triggers IDE auto-close deletion, Escape autocompletion dismissal, or Shift+Tab outdentation.

### Code Mode (`Option + Cmd + C`)
- Built for **VS Code**, **LeetCode (Monaco)**, **Xcode**, **Cursor**, **HackerRank**, and **Codeforces**.
- Prevents duplicate auto-closing pairs (`{}`, `()`, `[]`, `""`, `''`, `` `` ``) using lexical string/comment awareness so apostrophes inside comments (`// don't`) or C++ digit separators (`1'000'000`) never misfire.
- Lets the editor's auto-indent position new lines cleanly and emits exact Shift+Tab / outdent steps when returning to outer blocks (`public:`, Python dedents, closing `}`).

---

## Multi-Snippet Contest Queue (`⌥⌘]` / `⌥⌘[`)

You can queue multiple solutions in your clipboard at once by separating them with `// === NEXT ===`:

```cpp
// Problem 1
class Solution {
    // ...
};

// === NEXT ===

// Problem 2
class Solution {
    // ...
};
```

Press **`Option + Cmd + ]`** to advance to the next queued snippet or **`Option + Cmd + [`** to go back.
