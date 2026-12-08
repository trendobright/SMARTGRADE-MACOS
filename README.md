# SMARTGRADE — Study • Track • Excel

Personal academic management desktop application for Windows and macOS.

## Included in this release
- Student profile
- Subject and examination management
- Marks entry with validation
- Pooled-total and equal-examination-weighting calculation
- Completed / pending examination status handling
- Basic objective answer checker and manual-written-answer reminder
- Results summary
- Portable `.sgdata` export/import
- PDF academic summary
- SQLite backup and restore
- Light and dark themes
- Local SQLite storage

## Requirements
Python 3.12 recommended (Python 3.11+ may work), Windows 10/11 or macOS.
Install Python from https://www.python.org/downloads/ . On Windows, enable **Add Python to PATH**.

## Run on Windows
1. Extract the ZIP.
2. Open the extracted `SMARTGRADE` folder.
3. Double-click `RUN_WINDOWS.bat`.
4. The first run creates `.venv`, installs dependencies and starts SMARTGRADE.
5. Later runs start the app using the existing environment.

If Windows blocks the script, right-click it and choose **Run as administrator** only if your PC policy requires it; normally administrator rights are not needed.

## Run on macOS
1. Extract the ZIP.
2. Open Terminal and `cd` into the extracted SMARTGRADE folder.
3. Run `chmod +x RUN_MAC.command`.
4. Double-click `RUN_MAC.command`, or run `./RUN_MAC.command` from Terminal.

## Build a Windows executable
Run `packaging/windows/build_windows.bat` on a Windows PC with Python installed.
Output is placed in `dist/SMARTGRADE/SMARTGRADE.exe`. This is an executable folder build; it is not a signed installer.

## Build a macOS app
Run `packaging/macos/build_macos.sh` on a Mac. Output is `dist/SMARTGRADE.app`.
A `.dmg` can be created with `hdiutil create` after the app is built. Code signing/notarization require Apple developer credentials and a macOS build environment.

## Data location
The local database is stored at:
- Windows: `%USERPROFILE%\.smartgrade\smartgrade.sqlite3`
- macOS: `~/.smartgrade/smartgrade.sqlite3`

Use File Manager to export a `.sgdata` copy and Backup & Restore to create a SQLite backup. Keep backups in a separate location.

## Tests
Install dependencies, then run `python -m pytest`.

## Important limitations in version 1.0.0
This is a functional first release foundation, not yet every advanced feature in the master specification:
- Only one individual student profile per local installation.
- No multi-user accounts, cloud sync, online publishing, or teacher/admin portal.
- Subjects/exams are manageable; editing an existing subject/exam and advanced filtering are not yet in the UI.
- The answer checker performs basic exact normalized comparison for objective questions; written responses require manual review.
- Results visualization is a text summary rather than full interactive Matplotlib charts.
- PDF output is a basic academic summary, not a fully branded multi-page report-card suite.
- Import replaces the current dataset after confirmation; export is a separate copy, not live synchronization.
- Windows/macOS installers, signed binaries, and notarization are not included in this source ZIP. Build on the target operating system using the included scripts.
- The app has not been run in a native Windows or macOS environment in this workspace. Verify on your machine before using it for important records.

## Privacy
Records are stored locally. Protect your Windows/macOS user account and backups. Do not share exported files unless intended.
