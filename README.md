# Sigma Shortcut Virus Remover

Windows tool that restores files and folders hidden by the shortcut virus on USB drives and disks.

A free utility from [Sigma 4PC](https://sigma-4pc.com).

- Official page: https://sigma-4pc.com/2580/sigma-shortcut-virus-remover
- Facebook: https://www.facebook.com/sigma4pc

![Sigma Shortcut Virus Remover, Arabic interface](docs/screenshot-main.png)

## What it does

The shortcut virus replaces your files and folders with shortcuts and hides the originals by adding the
`hidden` and `system` attributes. This tool lists the drives that are actually connected, scans the drives or
the folder you pick, shows everything it finds, clears those two attributes so the files and folders show up
again, and helps you get rid of the leftover shortcuts.

It changes attributes only. It never deletes or edits your files, and it contains no network code at all.

## Features

- **Multi-drive selection:** a checkbox next to every drive or partition, as many as you like, plus
  "Select all" and "Clear all". One scan covers every ticked drive, results are grouped under a heading per
  drive (for example `D:\ — 3 results`), and the totals stay in the status bar. Scan is disabled while
  nothing is ticked.
- **Scan scope:** the ticked drives in full, or one folder chosen with "Select folder", which appears as a
  row in the same list with its own checkbox and is scanned in the same run. "Clear scope" removes that row.
- **Drive `C:` is protected as a drive:** it is never listed and can never be scanned as a whole. A folder
  on it can be scanned when you choose it explicitly.
- **Detection:** files and folders carrying `hidden/system` attributes, and infected `.lnk` shortcuts
  (missing target, or a target pointing at a script host).
- **Restore and Undo:** clears the attributes with counters and a per-item result table, and puts the
  original attributes back with one click.
- **Delete leftover shortcuts:** after a restore, moves to the Recycle Bin only those shortcuts whose
  original file or folder is back and visible. Anything with a missing target is left untouched and logged
  with the reason. Nothing is permanently deleted.
- **Full log:** every operation is timestamped, and "Save log" writes the results and the log to a UTF-8
  text file.
- **Two languages:** Arabic and English with one toggle in the header, every string from a single string
  table. The first run opens in English; after that the saved choice is restored.
- **Full right-to-left:** in Arabic the whole interface mirrors (columns, buttons, header, status bar,
  progress bar), with bidi isolation so paths are never reordered.
- **No installation:** one portable x86 executable that runs on 32-bit and 64-bit Windows 7 and newer, with
  no runtime libraries, DPI awareness and the version 6 common controls manifest.

![English interface](docs/screenshot-en.png)

## Requirements

- Windows 7 or newer, 32-bit or 64-bit (one single x86 build runs on both).
- No installation, no runtime libraries: one portable exe.

## Usage

1. Plug in the drive and run `Sigma-Shortcut-Virus-Remover-4.3.1.exe`.
2. Tick one or more drives in the list (or press "Select all"), and press "Refresh" if you plugged a drive
   in after start. For a single folder, press "Select folder": it appears as a row in the same list, and
   "Clear scope" removes it.
3. Press **Scan** and wait; results appear grouped per drive with type and state for each item.
4. Press **Restore** and confirm; items become "Restored".
5. If shortcuts are left over, press **Delete leftover shortcuts**: eligible ones are moved to the Recycle
   Bin after a confirmation with the exact count.
6. **Undo** puts the original attributes back; **Save log** writes the results and the log to a text file.
7. The language button in the header switches between Arabic and English. The first run is English; the
   choice you make is remembered for the next run.

The main button turns into **Stop** while a scan or restore is running.

## Building from source

Plain Win32 / C, no third-party libraries. You need a MinGW-w64 i686 toolchain (or zig):

```bash
# Debian/Ubuntu
sudo apt install gcc-mingw-w64-i686
./build.sh
```

`build.sh` picks the first toolchain it finds (MinGW-w64 i686, then zig cc), builds the resource file, links
the executable and packs `build/Sigma-Shortcut-Virus-Remover-<version>.exe` plus a zip with the
README and the license in `dist/`. Override with `CC=` and `WINDRES=` if needed.

The icon and the header logo are generated from the official Sigma 4PC logo:

```bash
python3 tools/make_logo.py assets/logo-source.jpg
```

## Repository layout

```
src/main.c          the whole program: UI, scanning, restore/undo, shortcut cleanup, log
src/app.rc          icon, manifest and version resources
src/app.manifest    common controls v6, DPI awareness, supported OS list
assets/             official logo as .ico, preview PNG and the GDI logo bitmap
docs/UI-SPEC.md     the interface specification (Arabic and English), one rule per section
docs/*.png          screenshots used in this README
tools/make_logo.py  turns the logo image into the icon and the GDI bitmap
build.sh            builds the exe and the release zip
```

## Notes

- The program is not code-signed, so Windows SmartScreen may warn on the first run: choose "More info" and
  then "Run anyway".
- Clearing `hidden/system` does not touch the contents of a file, but review the results before restoring if
  a drive contains files that were hidden on purpose.
- Drive `C:` is always excluded as a drive; only a folder you select explicitly on it can be scanned.

## License

Free to use by anyone. Modifying or redistributing a modified version needs prior written permission from
the project owner. Source-available, no derivatives without permission. See [LICENSE](LICENSE).

---

## نبذة بالعربية

أداة ويندوز مجانية تستعيد الملفات والمجلدات التي أخفاها فيروس الاختصارات على الفلاشات والأقراص، من إنتاج
[سيجما 4 بي سي](https://sigma-4pc.com).

- صفحة البرنامج: https://sigma-4pc.com/2580/sigma-shortcut-virus-remover
- صفحة الفيسبوك: https://www.facebook.com/sigma4pc

تفحص الأقراص المتصلة (بمربعات اختيار لكل قرص، أو مجلد واحد تختاره)، تعرض الملفات والمجلدات التي تحمل
السمتين `hidden/system` والاختصارات المصابة، ثم تزيل السمتين لتظهر الملفات مرة أخرى، مع سجل كامل وزر
تراجع. «حذف الاختصارات المتبقية» ينقل إلى سلة المحذوفات الاختصارات التي رجع ملفها الأصلي وظهوره فقط.
البرنامج يعدّل السمات فقط: لا حذف ولا تعديل لمحتوى الملفات، وبدون أي اتصال بالإنترنت.

الواجهة عربية وإنجليزية بزر تبديل، والترخيص يسمح بالاستخدام المجاني للجميع مع منع تعديل البرنامج أو توزيع
نسخة معدّلة دون إذن كتابي مسبق. راجع ملف [LICENSE](LICENSE) للنص الكامل.
