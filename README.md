# QuickFix

IT self-service fixer for **Windows 10/11** and **macOS**. Staff run it from a USB stick, describe the problem (or tick fixes from a list), and QuickFix applies safe, logged fixes, with a ticket and remote-help option when it can't.

This repository is the **update channel**. It holds no source code, only releases. Every QuickFix USB checks the **Latest** release here and updates itself.

## What's in a release

| File | Purpose |
|---|---|
| `manifest.json` | Version numbers, download links and SHA-256 fingerprints for everything below |
| `QuickFix.ps1` | Windows app (PowerShell 5.1, GUI + command line) |
| `QuickFix-mac.command` | macOS app (bash) |
| `approved-software.json` | Approved software list (only installed if a USB doesn't already have one) |
| `QuickFix-USB.zip` | Ready-to-use USB folder, including `QuickFix.exe`: unzip it to the top level of a new USB. Not used by automatic updates (from v3.7.1) |

## How updates work

**Windows:** `QuickFix.exe` on the USB reads `update.json`, then fetches
`https://github.com/ShelvinKumar/quickfix/releases/latest/download/manifest.json`
**before** the app window opens (6-second limit, "Checking for updates..." splash).
If the manifest version is newer, it downloads the new files and checks each SHA-256
against the manifest. Only files that match are installed.
If the USB is read-only, the update goes to `%LOCALAPPDATA%\QuickFix\app` instead.
With no internet, QuickFix just opens the version on the USB.

**macOS:** `QuickFix-mac.command` does the same check at start-up, then re-launches itself on the new version.

A file that fails the fingerprint check is thrown away; the existing version keeps running.

## Publishing a new version

1. Bump the version in `QuickFix.ps1` (and `VERSION=` in the Mac script).
2. Build the release files:
   ```powershell
   .\build\Publish-Update.ps1 -GitHubRepo ShelvinKumar/quickfix -Notes "What changed"
   ```
3. Create a release with tag `vX.Y`, attach the four files from `publish\`, and publish it as **Latest**.
4. Check `releases/latest/download/manifest.json` shows the new version.

USBs pick it up the next time QuickFix starts on a computer with internet.

## Highlights (v3.5)

- 116 Windows fixes and 64 Mac fixes, each graded Low / Medium / High risk
- Plain-English problem box ("my wifi keeps dropping", "printer offline")
- Admin-only **Full diagnostic scan**: finds every issue, you choose what to fix
- Laptop driver/BIOS updates for Dell, HP and Lenovo
- Restore points before risky changes, and a full log of every action

See the [releases](https://github.com/ShelvinKumar/quickfix/releases) for the full change history.
