<p align="center">🇸🇦 <a href="README.md">العربية</a> • 🇺🇸 <b>English</b></p>

# Updates

The latest version is **1.2.0**. Every version from 1.0.10 on is available to download from the table below or the [Releases page](https://github.com/Robin-DVL/Lawh/releases). Versions before 1.0.10 are no longer available, but their changelog is kept below for reference.

| Version | Date | Size | Download |
|---|---|---|---|
| **1.2.0** | 2026-12-25 | 21.2 MB | [Lawh-Setup-1.2.0.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.2.0/Lawh-Setup-1.2.0.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.2.0/Lawh-Setup-1.2.0.exe.sha256) |
| 1.1.0 | 2026-12-25 | 21.3 MB | [Lawh-Setup-1.1.0.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.1.0/Lawh-Setup-1.1.0.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.1.0/Lawh-Setup-1.1.0.exe.sha256) |
| 1.0.13 | 2026-12-25 | 21.4 MB | [Lawh-Setup-1.0.13.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.13/Lawh-Setup-1.0.13.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.13/Lawh-Setup-1.0.13.exe.sha256) |
| 1.0.12 | 2026-12-24 | 21.4 MB | [Lawh-Setup-1.0.12.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.12/Lawh-Setup-1.0.12.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.12/Lawh-Setup-1.0.12.exe.sha256) |
| 1.0.11 | 2026-12-17 | 21.4 MB | [Lawh-Setup-1.0.11.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.11/Lawh-Setup-1.0.11.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.11/Lawh-Setup-1.0.11.exe.sha256) |
| 1.0.10 | 2026-12-15 | 21.4 MB | [Lawh-Setup-1.0.10.exe](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.10/Lawh-Setup-1.0.10.exe), [checksum](https://github.com/Robin-DVL/Lawh/releases/download/v1.0.10/Lawh-Setup-1.0.10.exe.sha256) |

> **⚠️ Notice:** in 1.0.11 and every earlier version, Lawh may close a file you have open in PowerPoint and lose the changes you haven't saved. This is fixed in 1.0.12, so please update.

## How to update

1. Download the installer (click the link and the download starts right away).
2. Open Lawh, go to **Settings → Update from file…**, and pick the file.
3. Lawh closes, the update installs over your copy in the same place, and Lawh opens again on the new version.

You can also run the installer directly. You don't need to remove the old version, and your settings stay as they are.

> **If you have 1.0.0 or 1.0.1:** "Update from file" in those two versions doesn't finish the update. Close Lawh and run `Lawh-Setup-1.2.0.exe` yourself once.

---

## 1.2.0 · 2026-12-25

**New look**

- Lawh has a new identity: a new logo, icon and colors, in both the dark and light themes.
- The fonts now come with Lawh, so it looks the same on every PC.
- The side panels now sit against the window edges, which leaves more room for the slide.
- The progress bar is now one small block per slide, with the current one in yellow. Files with more than 12 slides keep the continuous bar.

**Fixes**

- File names that mix Arabic and English, like "مشروع Smart City", now show in the right order in the list.
- The file list no longer gets cut off at the edge when you make the window smaller.
- After playing a file with F6, Lawh always comes back to the last slide you reached.

## 1.1.0 · 2026-12-25

**New**

- **Put files in your own order:** drag a file in the list, or move the open file with Alt + ↑↓. Lawh remembers the order for each folder, new files go at the end, and file names don't change. "Sort by name again" removes your order.
- **PowerPoint files with their animations:** files with animations, transitions or video are marked in the list. Click "Play with animations" or press F6, and the file plays in PowerPoint itself from the same slide, then you come back to Lawh when it ends. It needs PowerPoint installed.
- Lawh tells you when a new version is out: a message appears, and the settings icon turns gold until you update. Nothing shows while you're presenting in full screen.
- To know this, it asks GitHub once a day for the latest version number only. It sends nothing about your files and downloads nothing by itself. You can turn it off in **Settings → Tell me when a new version is out**.

## 1.0.13 · 2026-12-25

**Fixes**

- A file that copies slowly into the folder (from a USB stick, for example) used to show "Couldn't open the file" and stay that way even though it was fine. Now Lawh waits for the copy to finish and prepares the file by itself, and if you open it early, it tells you the file is still being copied. This covers PowerPoint and PDF files.

## 1.0.12 · 2026-12-24

**Important**

- Lawh no longer closes a presentation you have open in PowerPoint. In earlier versions, if a file was open in PowerPoint with unsaved changes, Lawh could close it while preparing it, and the changes were lost.

**Fixes**

- The screen no longer turns off, and the PC doesn't go to sleep, while you present in full screen.
- If you edit and save a PowerPoint file while it's open in Lawh, it updates by itself and stays on the same page.
- Text filled into PDF form fields now shows.
- Dropping a file on the start screen opens that file, not the first one in the folder.
- Folders containing names with symbols like "10²" now open.
- The fullscreen file list updates if the folder changes while it's open, so it no longer opens a different file from the one you clicked.
- Preparing PowerPoint files no longer gets stuck if you refresh just as one finishes.
- Lawh no longer downloads PDFs from OneDrive just to count their pages.
- If the folder drops out for a moment (USB or network), the presentation stays open and carries on when it's back.
- Search treats "3" and "٣" as the same, and also "مسؤول" and "مسوول".
- Ctrl+F no longer exits fullscreen, and error messages follow the language if you change it.

## 1.0.11 · 2026-12-17

**Fixes**

- Search now ignores spaces, which matters for Arabic names: "عبد العزيز" finds "عبدالعزيز" and the other way round, and the same goes for any name starting with "عبد". The order of the words you search for doesn't matter either.

## 1.0.10 · 2026-12-15

**Improvements**

- Better wording for some of the Arabic text in the interface.
- The license notices inside the app are now complete: the Qt version and links to its source code, the RFC 8032 license text, and the PyInstaller notice.

## 1.0.9 · 2026-12-15

**Improvements**

- The ↻ refresh button under the file list now retries PowerPoint files that failed to convert. So if you install PowerPoint or LibreOffice after getting error L-101, press ↻ and the files open without closing Lawh.
- The presenting options in Settings have shorter names, and the explanation shows when you hover over them.
- The [error codes](../errors/README.en.md) page explains each code and its fix.

## 1.0.8 · 2026-12-15

**New**

- <kbd>Shift</kbd> + <kbd>↓</kbd> opens the next file and <kbd>Shift</kbd> + <kbd>↑</kbd> the previous one. It works even while presenting full screen, without leaving it, and shows the name of the file that opened. <kbd>Tab</kbd> still opens the file list.
- The slide number shows in the bottom right corner (like "5 / 20"), both in the normal view and full screen. You can turn it off in Settings.
- Each file in the list has its number in order, before its type.
- Every error message now comes with a code (like `L-101`), so if you have a problem, send the code and we'll know the cause.
- If neither PowerPoint nor LibreOffice is installed, Lawh says so clearly instead of showing a general message.

## 1.0.7 · 2026-12-15

**PowerPoint files open much faster**

- Lawh no longer starts and closes PowerPoint for every file. It keeps PowerPoint running in the background while you present, and closes it on its own after a few idle minutes or when you close Lawh. It never closes a PowerPoint window you opened yourself.
- As soon as you open a folder, Lawh prepares all the PowerPoint files in it in the background, starting with the file you're on and the next one. By the time you reach a file it's ready, and the file you pick always comes first.
- A new option in Settings, "Prepare PowerPoint files ahead" (on by default).
- In our test with 8 PowerPoint files, the wait went from 25 seconds to zero, and all the files were ready within 3 seconds.

## 1.0.6 · 2026-12-12

**Fixes**

- With automatic file switching on: if the next file is damaged or password protected, pressing Next moves on to the file after it instead of stopping the presentation.
- "Update from file" accepts the update file even if the browser renamed it (like adding "(1)"), because the signature is what decides.
- "Checking the update file…" shows while the check runs, and the temporary copies of update files are deleted automatically.

## 1.0.5 · 2026-12-09

**Signed updates, and a new PDF engine**

- "Update from file" now checks that the file is an official Lawh update before installing it. Every installer carries a digital signature, and Lawh refuses any file without one, any file changed by even a single byte, and any file with the same version as yours or older. The version number is read from the signature itself, so renaming the file doesn't help.
- Lawh copies the update file to its own temporary folder, checks that copy and runs it, so nobody can swap the file between the check and the launch.
- The PDF engine is now PDFium (the same engine Chrome uses) instead of the previous one.
- The notices and license texts of the open source libraries are now installed with the app.

## 1.0.4 · 2026-12-09

**Automatic file switching, file count, and uninstalling**

- A new option in **Settings → Presenting**: "After the last slide, go straight to the next file". When it's on, pressing Next on the last slide opens the next file from its first page (in full screen too). It's off by default.
- The file count shows above the file list in plain words ("3 files", "1 file"), and while searching it shows how many files matched out of all of them ("2 of 3").
- An **Uninstall Lawh…** button at the bottom of Settings, with a confirmation first. It removes Lawh, its settings and the temporary conversion files, and doesn't touch your files and presentations. You can also remove it from Windows Settings → Apps.

## 1.0.3 · 2026-12-08

**Test update**

- Exactly the same as 1.0.2, with a higher number so you can try "Update from file" from 1.0.2.

## 1.0.2 · 2026-12-08

**Fix for updating from a file**

- Lawh would say "Installing" and stay open, because the Settings window kept it from closing. The installer can't replace the files of a running program, so the update failed without any message.
- Now Lawh saves its settings and closes completely as soon as the installer starts, and the installer finishes and opens Lawh again on the new version.
- The installer now writes a log to `%LOCALAPPDATA%\Lawh\update-setup.log` in case we need to know what happened.

## 1.0.1 · 2026-12-08

**Lighter and faster to download**

- The installer is now 32.7 MB instead of 35.7, and the installed app is 94.5 MB instead of 108.
- We removed libraries the app doesn't use: encryption and networking, MFC, and extra image plugins.
- The update section in Settings now relies on "Update from file" only, because the repository is private.
- The self-test during the build now checks the icons, the checksum and PowerPoint conversion.

## 1.0.0 · 2026-12-08

**First release**

- Presents PDF and PowerPoint files (`.pptx` and `.ppt`), with macros always blocked.
- Files on one side, slides on the other, the page in the middle, and full screen presenting.
- File search, Arabic and English, and a dark or light theme.
- An installer: you choose the location, and a desktop shortcut is optional.
- The version number in the bottom right corner, and updating from Settings without uninstalling.
