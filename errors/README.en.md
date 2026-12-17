<p align="center">🇸🇦 <a href="README.md">العربية</a> • 🇺🇸 <b>English</b></p>

# Error codes and fixes

Every error message in Lawh comes with a code, such as "Error code: L-101". Find the code here and try the suggested fix.

If that doesn't solve it, [open an issue](https://github.com/Robin-DVL/Lawh/issues/new/choose) with:
1. **The code**.
2. **The name of the file** that had the problem (if there was one).
3. **The log file**, if you can: paste this path into the File Explorer address bar and press Enter:
   `%LOCALAPPDATA%\Lawh`
   Then attach `lawh.log`. The log only has the names of the files you opened and the error details, and none of the contents of your files.

| Code | Problem in short |
|---|---|
| [L-101](#l-101) | No program to convert PowerPoint files |
| [L-102](#l-102) | A PowerPoint file didn't convert |
| [L-103](#l-103) | The PowerPoint file is password protected |
| [L-104](#l-104) | The conversion took too long and was stopped |
| [L-201](#l-201) | The file is damaged or in an unsupported format |
| [L-202](#l-202) | The PDF file is password protected |
| [L-203](#l-203) | The file has no pages |
| [L-204](#l-204) | A page didn't display |
| [L-301](#l-301) | Couldn't reach the update server |
| [L-302](#l-302) | The update file failed the check |
| [L-303](#l-303) | The latest version has no installer |
| [L-304](#l-304) | The update file is larger than expected |
| [L-305](#l-305) | Not an official update (no signature) |
| [L-306](#l-306) | The update file was modified or is damaged |
| [L-307](#l-307) | The update file is the same version as yours or older |
| [L-308](#l-308) | Couldn't read or run the update file |

---

## PowerPoint files

Lawh converts each PowerPoint file to PDF once before presenting it, and keeps the converted copy so the file opens right away next time. Converting needs **Microsoft PowerPoint** installed and activated, or the free **LibreOffice** instead.

### L-101

**Problem:** neither PowerPoint nor LibreOffice is installed, so Lawh can't convert PowerPoint files. PDF files work as usual.

**Fix:**
1. If you have a Microsoft 365 or Office subscription, install PowerPoint. It's the fastest and most accurate option.
2. Or install the free **[LibreOffice](https://www.libreoffice.org/download/download/)**.
3. After installing, click the ↻ button under the file list (from version 1.0.9), or close Lawh and open it again.

### L-102

**Problem:** a conversion program is installed, but the file didn't convert.

**Common causes and fixes:**
1. **PowerPoint isn't activated** or its trial has ended: PowerPoint can open files but not save them. Open PowerPoint and see if it asks you to sign in or activate, or install the free LibreOffice.
2. **The file itself has a problem:** open it in PowerPoint. If it offers to repair the file or shows an error, save the repaired file under a new name and try that one.
3. **The file is open for editing in PowerPoint**, or it's in a OneDrive folder and hasn't fully downloaded: close PowerPoint, make sure the file is downloaded to the PC, then click the ↻ button under the file list (from version 1.0.9), or close Lawh and open it again.
4. **A PowerPoint window is waiting for an answer** (like a sign-in or an update): open PowerPoint, close any open dialog, and try again.

### L-103

**Problem:** the file is password protected, and Lawh can't open it without the password.

**Fix:** open the file in PowerPoint, go to File → Info → Protect Presentation → Encrypt with Password, delete the password and save. Then click the ↻ button under the file list (from version 1.0.9), or close Lawh and open it again.

### L-104

**Problem:** the conversion took more than 3 minutes, so Lawh stopped it to avoid hanging.

**Fix:**
1. PowerPoint is usually stuck on a hidden window. Close Lawh, open Task Manager (Ctrl + Shift + Esc), end **PowerPoint** if it's there, then open Lawh again.
2. If the file is very large (videos or lots of big images), open it in PowerPoint and try "Compress Pictures".
3. If it keeps happening with the same file only, send us the code and the log.

---

## PDF files

### L-201

**Problem:** the file is damaged, or it ends in .pdf but isn't really a PDF (for example, a download that didn't finish).

**Fix:** open the file in your browser (Edge or Chrome). If it doesn't open there either, the file itself is damaged: download or copy it again.

### L-202

**Problem:** the PDF file needs a password to open.

**Fix:** open it in your browser with the password, and print it to "Microsoft Print to PDF" to get a copy without a password. Use the new copy in Lawh.

### L-203

**Problem:** the file has no pages at all.

**Fix:** the export or download probably didn't finish. Export or download it again.

### L-204

**Problem:** Lawh couldn't draw one page, and the rest work.

**Fix:** go to the next page and back, or resize the window. If the same page still doesn't show, send us the code and the page number.

---

## Updates

Lawh only installs an update that is **signed** by the Lawh developer, so nobody can pass you a different program as a "Lawh update". Only download updates from the **[official updates page](../update/README.en.md)**.

### L-301

**Problem:** Lawh couldn't reach the update server.

**Fix:** check your internet connection and try again later. Or download the update yourself from the updates page and use "Update from file…" in Settings.

### L-302

**Problem:** the downloaded update file failed the check, so it wasn't installed.

**Fix:** the download was probably cut off. Download it again from the updates page.

### L-303

**Problem:** the latest published version has no installer file.

**Fix:** this is a problem on our side. Download the update yourself from the updates page, or try again later.

### L-304

**Problem:** the update file is larger than the allowed size, so Lawh stopped the download as a precaution.

**Fix:** download the update yourself from the updates page, and check that its checksum (SHA-256) matches the one listed next to it.

### L-305

**Problem:** the file you picked in "Update from file…" doesn't have Lawh's signature, so it isn't an official update. It could be a very old version (before 1.0.5), a different file, or a fake one.

**Fix:** don't run it. Only download updates from the official updates page.

### L-306

**Problem:** the file has a signature, but its contents changed after it was signed: it's either damaged or someone modified it.

**Fix:** delete it and download it again from the official updates page. If it happens again with a file from the official page, send us the code.

### L-307

**Problem:** the file you picked is the same version you have, or older. Lawh refuses it so nobody can roll you back to an older version.

**Fix:**
- To reinstall **the same version** (for example, after the file was updated under the same number): close Lawh and double-click the installer yourself. It installs over your current copy, and your settings and files aren't affected.
- If the file is **older** than your version, you don't need it. Your copy is newer.

### L-308

**Problem:** Lawh couldn't read or run the update file: for example, the file was deleted or moved, your antivirus blocked it, or you picked a file that isn't an `.exe`.

**Fix:**
1. Make sure the file exists and ends in `.exe`.
2. If your antivirus deleted or blocked it, download it again from the official page.
3. Or close Lawh and double-click the installer yourself.
