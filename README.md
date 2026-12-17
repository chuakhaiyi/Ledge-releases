# Ledge

**Sticky notes that live on the edge of your screen.**

Ledge is a sticky-notes app for Windows 10 and 11. Your notes sit in a slim strip at the edge of the screen, out of your way. Hover to peek, click to open, and press a hotkey to write a new one. Ledge is free, with an optional one-time **Ledge Pro** upgrade.

<p>
  <a href="https://github.com/chuakhaiyi/Ledge-releases/releases/latest/download/Ledge-Setup.exe"><img src="https://img.shields.io/badge/Download-Ledge--Setup.exe-blue?style=for-the-badge" alt="Download Ledge-Setup.exe"></a>
  <a href="https://github.com/chuakhaiyi/Ledge-releases/releases"><img src="https://img.shields.io/github/v/release/chuakhaiyi/Ledge-releases?style=for-the-badge" alt="Latest release"></a>
  <a href="https://ledge.convistudio.workers.dev"><img src="https://img.shields.io/badge/Website-ledge-555?style=for-the-badge" alt="Website"></a>
</p>

## Features

| Feature | What it does |
|---------|--------------|
| **Edge dock** | Notes stack up at the left, right or top edge of the screen: a 20px strip that opens when you hover over it. |
| **Hover to peek** | Hover the edge for a preview of each note's first words, or hover a tab to see the whole note. |
| **Click to open** | A note opens as a floating window that you can move and resize. |
| **Keyboard first** | `Ctrl+Alt+N` new note, `Ctrl+Alt+A` all notes, `Ctrl+Alt+D` focus the dock, `Ctrl+.` change colour, `Esc` close. You can change every hotkey. |
| **Rich notes** | Paste screenshots, attach files, use clickable links and lists, and write code blocks that close brackets and keep their colours as you type. |
| **8 colours** | Butter, Clay, Moss, Sky, Blush, Slate, Sand and Ink: soft, paper-like tones. |
| **Pin and archive** | Pin the notes that matter. Archive the rest without deleting them. |
| **10-second undo** | Deleted a note by mistake? Undo it from the message that appears, or press `Ctrl+Z`. |
| **Light and dark** | Follows your Windows theme, or set it yourself. |
| **Stays out of games** | The dock hides while a game or other full-screen app is running. |
| **Private** | No account, no cloud, no tracking. Your notes stay on your PC. |

## Ledge Pro

Ledge is free. A one-time **Ledge Pro** upgrade adds:

- **Daily backups**: a copy of your notes every day, with the last 30 days kept.
- **Version history**: see and bring back earlier text of a note.
- **Reminders**: a note pops up at the time you choose.
- **Tags**: tag notes, then filter or search by `#tag`.
- **Password-locked notes**: the text is encrypted with AES-256-GCM. A forgotten password cannot be recovered.
- **Custom colours and themes**: any note colour, the Midnight and Paper themes, and a theme you design yourself.
- **Portable mode**: keep your notes next to `Ledge.exe` on a USB stick.

Buy Pro from **Settings → Pro** in the app. One licence key works on one PC at a time.

## Install

1. Download [`Ledge-Setup.exe`](https://github.com/chuakhaiyi/Ledge-releases/releases/latest/download/Ledge-Setup.exe).
2. Run it. Ledge installs for your Windows account only and does not need administrator rights. The installer is not code-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway**.
3. Press `Ctrl+Alt+N` and start writing.

To use Ledge without installing it, download `Ledge-Portable-win-x64.zip` from [Releases](https://github.com/chuakhaiyi/Ledge-releases/releases) instead. Each download has a `.sha256` file so you can check that it arrived intact.

Ledge checks this repository for new versions. You can turn the check off in Settings.

## Your data

- Notes are saved as plain JSON in `%APPDATA%\Ledge`, or next to `Ledge.exe` in portable mode.
- Ledge saves to a temporary file and then renames it, so a crash cannot corrupt your notes.
- Ledge goes online only to check for updates and, with Pro, to check your licence key, which sends the key and the PC name. It never sends your notes.
- Uninstalling Ledge keeps your notes and settings.

## About this repository

This repository holds Ledge's installers and release notes. Ledge's source code is private.

Built by [Louis](https://github.com/chuakhaiyi) with C#, WPF and .NET 10.

## Licence

Copyright © 2026 ConviStudio. All rights reserved. Ledge is proprietary software: you may not copy, modify, redistribute or resell it without written permission. See [LICENSE.txt](LICENSE.txt).
