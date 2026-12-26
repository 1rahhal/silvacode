<div align="center">

<img src="docs/icon.png" width="104" alt="">

# silvacode

# ∞ Infinite quota

### You never run out. A limit hits, silvacode gets a new IP and your message goes through.

**∞ Infinite subagents** · **Every free OpenCode model** · **No account needed**

[![Windows](https://img.shields.io/badge/download-windows-7c2dff?labelColor=0b0a10&style=for-the-badge)](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode.exe)
[![Linux](https://img.shields.io/badge/download-linux-b18cff?labelColor=0b0a10&style=for-the-badge)](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode-linux-x64)
[![Version](https://img.shields.io/github/v/release/1rahhal/silvacode?label=version&color=4a2a8c&labelColor=0b0a10&style=for-the-badge)](https://github.com/1rahhal/silvacode/releases/latest)

<img src="docs/chat.webp" width="100%" alt="silvacode at work: a chat, three subagents running and the checklist">

</div>

## Why silvacode

### ∞ Infinite quota
The free models of OpenCode stop after a while. silvacode does not: it sees the limit, changes the IP through its own built-in tunnel and sends the message again, by itself. You keep working. If no IP is free at that moment, your message waits and is sent as soon as one works.

### ∞ Infinite subagents
Set any number, or no limit at all. The model splits real work into parts and gives each to its own helper, all at the same time. You see what each one is doing.

### Every free OpenCode model
All free models that OpenCode offers are in the menu, marked **Free**. New ones appear by themselves. Each chat remembers its own model.

<table>
<tr><td><img src="docs/models.webp" alt="The model menu with the free models"></td><td><img src="docs/usage.webp" alt="The usage page with a calendar"></td></tr>
</table>

## Get it

**Windows** 10 (1803 or newer) or 11, 64-bit: download **[silvacode.exe](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode.exe)** and open it. Windows may say "Windows protected your PC", because silvacode is not signed. Choose **More info**, then **Run anyway**.

**Linux** on 64-bit Intel and AMD PCs: download **[silvacode-linux-x64](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode-linux-x64)**, then

```sh
chmod +x silvacode-linux-x64 && ./silvacode-linux-x64
```

After that it is in the app menu. Tested on Ubuntu 22.04 and 24.04, Fedora and Arch.

That one file is the whole app, and it **keeps itself up to date**: every start gets the newest version first, usually about 5 MB, checked against its SHA-256. Old versions are deleted. If OpenCode is not on your PC, silvacode offers to get the official one.

## What else it does

| | |
|---|---|
| **Checklist** | The model's tasks and your own in one list, with time and progress. Add, drag and remove tasks while it works. |
| **Nothing waits in silence** | Every step of the start is shown with its clock. Failed starts are tried again by themselves. |
| **Usage** | Chats, messages, tokens, streaks and a calendar, for 7 days, 30 days or always. |
| **Graphify** | Optional: a map of your project, so the model finds things without reading whole files. You can fly through it as a galaxy. |
| **Older chats** | Chats made in OpenCode itself are listed too and go on where they stopped. |
| **Your order** | Drag chats and projects, or press `Alt` and an arrow key. |
| **Light on slow PCs** | The background makes itself simpler before it slows anything down. |

<details>
<summary><b>Good to know</b></summary>

- **Where things are**: the app unpacks to `%LOCALAPPDATA%\silvacode` (Linux: `~/.local/share/silvacode`), about 300 MB. Chats and the tunnel's device key are in `%APPDATA%\silvacode` (Linux: `~/.config/silvacode`). A folder called `silvacode-data` next to the file keeps them there instead.
- **The tunnel comes first**: you can send as soon as OpenCode runs through it. The message box shows how far it is.
- **When it does not connect**: it tries every way out (TCP, QUIC, other ports, IPv6), says what is wrong, and "Copy details" gives a report to send along.
- **OpenCode**: version 2.3 or newer, from npm, pnpm, bun, Yarn, Volta, scoop, Chocolatey, winget, the install script or the desktop app.
- **Graphify** is downloaded when you turn it on (about 60 MB on Windows, 150 MB on Linux) and deleted when no project uses it. The map is made on your PC, and nothing is put into the project's folder.
- **Percentages** with `~` are estimates, those without were given by the model.
- **Linux systems that forbid user namespaces to downloaded programs** (Ubuntu since 23.10): Chromium's inner sandbox cannot run there, so silvacode starts without it.

</details>

## Languages

| Language | Used for |
|---|---|
| **JavaScript** | the app, the tunnel's control, updates on Linux, tests, the build |
| **CSS** | the look |
| **GLSL** | the black hole in the background, inside the JavaScript |
| **HTML** | the page |
| **C** | the Windows starter that unpacks and updates |
| **Shell** | the Linux starter |
| **PowerShell** and **Batch** | shortcuts for working on it |

## Other people's work in here

[usque](https://github.com/Diniboy1123/usque) (MIT), Archivo and IBM Plex Mono (OFL), Electron (MIT). Not included but downloaded when it is turned on: [graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0), with [uv](https://github.com/astral-sh/uv) (MIT or Apache-2.0). The licences are inside the app.

silvacode is not made by or connected to OpenCode.
