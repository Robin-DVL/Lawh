<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/lawh-banner-light.png">
  <img src="images/lawh-banner-dark.png" width="100%" alt="Lawh: a PDF and PowerPoint viewer for presenting to students and audiences">
</picture>

<p align="center">🇸🇦 <a href="README.md">العربية</a> • 🇺🇸 <b>English</b></p>

### ⬇️ [Download Lawh 1.0.12](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.12/Lawh-Setup-1.0.12.exe)

Windows 10 and 11 (64-bit), 21.4 MB. [SHA-256 checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.12/Lawh-Setup-1.0.12.exe.sha256), and [earlier versions and changelog](update/README.en.md).

> **⚠️ Important notice for 1.0.11 and every earlier version**
>
> If a PowerPoint file is open with unsaved changes and you open its folder in Lawh, Lawh may close the file in PowerPoint and the changes are lost without asking you.
>
> **This is fixed in 1.0.12.** Download the new version and update your copy. Until you do, save and close your file in PowerPoint before opening its folder in Lawh.

Lawh (لوح, Arabic for "board") is a small Windows app for presenting PDF and PowerPoint files from one folder. It's meant for anyone who teaches or presents from several files in the same session. You open the folder once, the files show up on one side and the slides on the other, and you press <kbd>F5</kbd> to present.

<p align="center">
  <img src="images/app-light-en.png" width="100%" alt="Lawh in English with the light theme: the file list, the current slide in the middle, and slide thumbnails on the side">
</p>

## ✨ What it does

Lawh opens `.pdf`, `.pptx` and `.ppt` files from the same folder and lists them by name, with a number and a file type badge for each one. It converts PowerPoint files once in the background and keeps the result, so they open straight away next time. Macros inside PowerPoint files never run.

While presenting, you move through slides with the arrow keys, the space bar or a presentation remote. <kbd>Shift</kbd> plus an arrow key jumps to the next file without leaving full screen. The slide number shows in the bottom right corner, and you can black out the screen with <kbd>B</kbd> or turn it white with <kbd>W</kbd>. There's also an option to move to the next file on its own after the last slide.

The interface comes in Arabic and English, with a dark or light theme.

<table>
<tr>
<td width="50%" align="center"><img src="images/start-dark-ar.png" alt="The start screen for picking a folder, in Arabic"><br><sub>Start screen (Arabic)</sub></td>
<td width="50%" align="center"><img src="images/settings-dark-ar.png" width="80%" alt="The settings window, in Arabic"><br><sub>Settings (Arabic)</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="images/app-dark-ar.png" alt="Lawh in Arabic with the dark theme"><br><sub>Dark theme in Arabic</sub></td>
</tr>
</table>

## 🧰 Requirements

PDF files work on any Windows PC with nothing else installed.

Lawh converts PowerPoint files before presenting them, so it needs Microsoft PowerPoint installed and activated. If you don't have PowerPoint, the free [LibreOffice](https://www.libreoffice.org/download/download/) is enough, but PowerPoint is faster and the slides look closer to the original.

## 📌 Before you download

- **PowerPoint slides are shown as still pages.** Animations, transitions, video and audio don't play in Lawh. If your presentation depends on them, present it from PowerPoint itself.
- **University and school computers** often block any program the IT department hasn't approved, and Lawh may be blocked there. Try it on the classroom computer before the day you present, use your own laptop, or ask IT to allow it. Keep a PDF copy of your slides with you as a backup.
- **Lawh sorts files by name and doesn't know your presentation schedule.** If you need a certain order, put a number at the start of each file name, like `01 Ahmed` and `02 Sara`. While presenting, you can also press <kbd>Tab</kbd> and pick any file, whatever the order.
- **Password-protected files** don't open in Lawh.

## 📦 Installing

**1. Download the file** from the link above. It's called `Lawh-Setup-1.0.12.exe`. If your browser says the file isn't commonly downloaded, choose Keep.

**2. Run it.** The first time, Windows will probably show a "Windows protected your PC" warning. It shows up for any new program without a paid code-signing certificate, and Lawh doesn't have one yet. Click **More info**, then **Run anyway**.

<table>
<tr>
<td width="50%" align="center"><img src="images/install/smartscreen-1.png" alt="The Windows protected your PC warning, with a More info link under the text"><br><sub>Click More info</sub></td>
<td width="50%" align="center"><img src="images/install/smartscreen-2.png" alt="The same warning after More info, now with a Run anyway button"><br><sub>Then Run anyway</sub></td>
</tr>
</table>

**3. Go through the installer.** Click Next on every step unless you want to change something. The installer puts Lawh in your own user account, so it doesn't ask for administrator rights. It runs in English or Arabic; the screenshots below show the Arabic version.

<table>
<tr>
<td width="50%" align="center"><img src="images/install/setup-1-welcome.png" alt="The Lawh installer welcome screen"><br><sub>Welcome</sub></td>
<td width="50%" align="center"><img src="images/install/setup-2-folder.png" alt="The install location screen"><br><sub>Install location, leave it as it is</sub></td>
</tr>
<tr>
<td align="center"><img src="images/install/setup-3-shortcut.png" alt="The option to create a desktop shortcut"><br><sub>Desktop shortcut, if you want one</sub></td>
<td align="center"><img src="images/install/setup-4-ready.png" alt="The ready to install screen with the Install button"><br><sub>Click Install</sub></td>
</tr>
</table>

**4. Open Lawh** from the Start menu or the shortcut, and pick the folder with your files.

## 🔄 Updating

Lawh doesn't connect to the internet, so it can't tell you when a new version is out. Check this page from time to time, or if you have a GitHub account, click **Watch → Custom → Releases** at the top to get a notification for each release.

To update, download the new version from here. Then, in Lawh, open Settings, click "Update from file…" and choose the file. Lawh checks that the file is signed by me before installing it, and refuses any file that has been modified or is older than your copy. Your settings stay as they are.

## 🗑️ Uninstalling

From Settings inside Lawh, click "Uninstall Lawh…", or use Windows Settings → Apps. Your files and presentations are not deleted.

## ⌨️ Keyboard shortcuts

| Shortcut | What it does |
|---|---|
| <kbd>→</kbd> <kbd>↓</kbd> <kbd>Space</kbd> <kbd>Enter</kbd> | Next slide |
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>Backspace</kbd> | Previous slide |
| <kbd>Home</kbd> / <kbd>End</kbd> | First slide / last slide |
| <kbd>Shift</kbd> + <kbd>↓</kbd> / <kbd>↑</kbd> | Next / previous file, even while presenting |
| <kbd>Ctrl</kbd> + <kbd>→</kbd> / <kbd>←</kbd> | Next / previous file |
| <kbd>Tab</kbd> | File list while presenting |
| <kbd>F5</kbd> or <kbd>F11</kbd> | Present full screen |
| <kbd>Esc</kbd> | Stop presenting |
| <kbd>B</kbd> / <kbd>W</kbd> | Black / white screen while presenting |
| <kbd>Ctrl</kbd> + <kbd>F</kbd> | Search files |
| <kbd>Ctrl</kbd> + <kbd>,</kbd> | Settings |

## 🛠️ If you get an error

Every error message in Lawh comes with a code, such as `L-101`. The [error codes page](errors/README.en.md) explains each code and how to fix it. If that doesn't solve it, [open an issue](https://github.com/Robin-DVL/Lawh/issues/new/choose) and choose "Report a problem". The form asks for the code, your version and what happened, and explains how to attach the log file.

## 🔒 Security

Only download Lawh from this page. A copy from anywhere else could have been modified.

Every official installer carries my digital signature, and Lawh checks it when updating. That protects updates, but it doesn't prove anything the first time you install, because Windows doesn't recognize this signature.

The app doesn't send anything from your computer anywhere, and your files and settings stay on your PC. Since the source code isn't published, you can check this yourself: open Resource Monitor in Windows, go to the Network tab while Lawh is running, and you won't find `Lawh.exe` among the programs using the network.

**Checking the file (optional):** if you got the installer from somewhere other than this page, like a USB stick or a group chat, and want to make sure it's the original, compare its checksum. Run this command in PowerShell in the folder that has the file. The result must match the value under the command. Upper and lower case don't matter, but if any letter or digit differs, don't run the file.

```powershell
Get-FileHash .\Lawh-Setup-1.0.12.exe -Algorithm SHA256
```

Checksum for 1.0.12:

```text
d05c52a110b789b63cb17f3921891c70bc30653e20473a73cdc7a54144a1be6a
```

## 🤖 How Lawh was built

Lawh was built with the help of AI, using Claude by Anthropic, under my supervision. I decide what goes in, and I review and test every change before a version is released.

## 📄 License

Lawh is free, and its source code is not published. All rights reserved, which doesn't limit any right the licenses of the libraries it uses give you. For example, the LGPL lets you modify and replace the Qt libraries, and reverse engineer Lawh as far as needed to debug those modifications.

Lawh uses open source libraries, mainly Qt for Python (PySide6) under the LGPL-3.0 license, and PDFium to display PDF files. Their names, licenses and source code links are in `THIRD_PARTY_NOTICES.txt` and the `licenses` folder inside the program folder after installing. The Qt libraries are separate DLL files in the `_internal` folder, and you can replace them with a compatible build of your own.
