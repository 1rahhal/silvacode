# silvacode

**[Download silvacode.exe](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode.exe)** for Windows 10 (1803 or newer) and 11, 64-bit

**[Download silvacode-linux-x64](https://github.com/1rahhal/silvacode/releases/latest/download/silvacode-linux-x64)** for Linux on 64-bit Intel and AMD PCs

That one file is the whole app. The first start unpacks it to `%LOCALAPPDATA%\silvacode` on Windows and `~/.local/share/silvacode` on Linux; later starts are immediate.

On Linux, allow the file to run once, then start it: `chmod +x silvacode-linux-x64 && ./silvacode-linux-x64` (or Properties, Permissions, "Allow executing"). After that silvacode is in the app menu. It is tested on Ubuntu 22.04 and 24.04, Fedora and Arch.

- **Always the newest version**: at every start the file asks this page for the newest release and gets it first. Usually that is only the app part (about 5 MB); when Electron or the starter changed it is the whole file, which then replaces itself. Downloads are checked against their SHA-256. Without internet the version that is there starts, and the waiting screen says so. On Windows a click on the window skips a download.
- **No old versions left behind**: after an update every older copy, download and leftover is deleted, also when a program from it was still stuck. Only the newest copy stays (about 300 MB).
- **Your order**: drag chats and projects in the sidebar, or press Alt and an arrow key. A project whose chats were dragged keeps that order; new chats go on top.
- **Checklist**: always at the top right. The model's tasks and your own are in it, each with its time and how far it is. Add tasks yourself, drag them (or press Alt and an arrow key) and remove them, as long as they have not been started; they are done from top to bottom. A percentage with `~` is an estimate from the steps done so far, one without it was given by the model.
- **Subagents**: for real work the model starts helpers by itself and gives each a separate part; a greeting or a small edit goes without. The Subagents button at the top sets how many may run at once: any number, a preset, off, or no limit. The checklist shows which are running and what each one does. Every one uses quota.
- **Usage**: chats, messages, tokens, streaks, a calendar and every model, for 7 days, 30 days or always. It counts everything OpenCode did on this PC.
- **Graphify** (optional, off at first, in Extensions): a map of the whole project, so the model looks up where things are instead of reading whole files. "View graphify" shows it as a galaxy to search and click through. It is made on this PC without a model. It is downloaded when you turn it on (about 60 MB on Windows, 150 MB on Linux) and deleted when no project uses it any more. Nothing is put into the project's folder.
- **Light on slow PCs**: the background measures itself and gives up sharpness, then speed, then movement before it slows anything down. It can also be stopped in Extensions.
- **Own model per chat**: model, thinking level and Build or Plan belong to the chat. A new chat starts with the ones picked last.
- **OpenCode**: silvacode uses the newest OpenCode it finds (npm, pnpm, bun, Yarn, Volta, scoop, Chocolatey, winget, the install script, or the desktop app), from version 2.3. If there is none it offers to download the official one, checked against its published hash, into its own folder.
- **openWARP first**: nothing can be sent until OpenCode runs through the tunnel; the message box shows how far it is.
- **No free IP**: the message is not lost. It waits, tries again after 1, 2, 5 and then every 10 minutes, and is sent as soon as an IP works. Stop ends it.
- **Nothing waits in silence**: the waiting screen lists each step with its clock and every problem as it happens. Every step has a time limit, a silent engine is replaced after 45 seconds, failed starts are tried again by themselves (after 10, 20, 40, then 60 seconds), and "Start over" and "Copy details" appear after 12 seconds.
- **Older chats**: chats made in OpenCode itself are listed by folder and continue the same session. Vera's and scripted ones (`opencode run`) are left out.
- **Data**: chats and the WARP device key are in `%APPDATA%\silvacode` (Linux: `~/.config/silvacode`). Make a folder called `silvacode-data` next to the file to keep them there instead.
- **Not signed**: on another PC Windows may say "Windows protected your PC" the first time. Choose More info, then Run anyway.
- **Linux systems that forbid user namespaces to downloaded programs** (Ubuntu since 23.10): Chromium's inner sandbox cannot run there, so silvacode starts without it. If a library is missing, the start says which one.

- **When it does not connect**: it races every way out (TCP, QUIC, other ports, IPv6), keeps retrying by itself, says what is wrong, and "Copy details" gives a report to send along.

## Other people's work in here

[usque](https://github.com/Diniboy1123/usque) (MIT), Archivo and IBM Plex Mono (OFL), Electron (MIT). Not included but downloaded when it is turned on: [graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0), with [uv](https://github.com/astral-sh/uv) (MIT or Apache-2.0). The licences are inside the app.
