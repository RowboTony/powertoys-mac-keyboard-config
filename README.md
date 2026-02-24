# Mac-Style Key Remap for Windows (PowerToys)

**Last Updated:** 2026-02-22

## Purpose

Provides macOS-style ⌘ shortcuts on Windows while preserving core Windows key system shortcuts.

## Requirements

- Any Mac keyboard (or keyboard with Mac layout)
- If your keyboard has a Mac/Windows switch, set it to Mac mode

## Keyboard Shortcuts

| Mac Shortcut | Windows Result |
|--------------|----------------|
| ⌘ + C | Ctrl + C (Copy) |
| ⌘ + V | Ctrl + V (Paste) |
| ⌘ + X | Ctrl + X (Cut) |
| ⌘ + Z | Ctrl + Z (Undo) |
| ⌘ + A | Ctrl + A (Select All) |
| ⌘ + W | Ctrl + W (Close Tab) |
| ⌘ + T | Ctrl + T (New Tab) |
| ⌘ + Tab | Alt + Tab (App Switcher) |
| ⌘ + Q | Alt + F4 (Close App) |

## Notes

- Native Ctrl shortcuts continue to function normally
- Win + L, Win + S, Win + Shift + S remain functional
- Power menu still accessible via right-click Start
- Works locally and over remote desktop solutions

## Known Limitations

**Elevated and System Windows:** Remapped shortcuts will not work in elevated (admin) or system windows, including:
- Windows Settings
- PowerToys configuration window
- Task Manager
- Other apps running with administrator privileges

This is a Windows security feature - PowerToys runs at user-level and cannot inject keystrokes into higher-privileged processes.

## Windows Shortcuts Overridden

The following default Windows shortcuts are overridden by this configuration:

- Win + V (Clipboard History)
- Win + A (Quick Settings)
- Win + Z (Snap Layouts)
- Win + X (Power menu shortcut)
- Win + T (Taskbar cycling)
- Win + Q (Search/Copilot depending on config)

## Installation

### Prerequisites

1. Install [Microsoft PowerToys](https://github.com/microsoft/PowerToys)
2. Open PowerToys Keyboard Manager at least once to initialize it

### Deployment Steps

1. Close PowerToys completely (exit from system tray)
2. Copy `Keyboard Manager/default.json` to (replacing any existing file):
   ```
   %LOCALAPPDATA%\Microsoft\PowerToys\Keyboard Manager\
   ```
3. Restart PowerToys

### Result

You'll have macOS muscle memory on Windows with minimal OS disruption.
