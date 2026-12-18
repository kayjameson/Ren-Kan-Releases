# Ren'Kan: Linked Library

Ren'Kan keeps your Ren'Py games, their saves and their details in one library that syncs between Windows, macOS
and Linux through the cloud account you already use.

**Website and docs:** https://renkan.dev

## Download

Get the newest version from [Releases](https://github.com/kayjameson/Ren-Kan-Releases/releases/latest):

- **Windows (64-bit):** `RenKan-<version>-windows-x64.msi`
- **Mac with Apple silicon (M1 and later):** `RenKan-<version>-macos-arm64.dmg`
- **Intel Mac:** `RenKan-<version>-macos-x64.dmg`
- The Mac apps also come as `.zip` files (`RenKan-<version>-macos-arm64.zip`, `RenKan-<version>-macos-x64.zip`); Ren'Kan updates itself from those.

Linux can be a version ahead of Windows and Mac. Take the newest release with Linux files from
[all releases](https://github.com/kayjameson/Ren-Kan-Releases/releases):

- **Ubuntu 24.04, Debian 13 and later (64-bit):** `RenKan-<version>-linux-x64.deb`
- **Other Linux, such as Fedora and Arch (64-bit):** `RenKan-<version>-linux-x64.tar.gz`; unpack it and run `RenKan/bin/RenKan`.

After the first install, Ren'Kan updates itself from this page (Settings > About), never while a game is running.
On Linux it tells you about a new version, and you install it yourself.
Ren'Kan is free on desktop.

## Opening it the first time

- **Windows:** the installer is not signed yet, so SmartScreen says "Windows protected your PC". Choose
  **More info**, then **Run anyway**.
- **macOS:** open the `.dmg`, drag Ren'Kan onto the Applications folder next to it and open it from
  Applications. The app and the disk image are signed and notarized by Apple.

## Report a bug

In Ren'Kan, choose **Settings > About > Report a bug**. It opens a
[bug report](https://github.com/kayjameson/Ren-Kan-Releases/issues/new?template=bug_report.yml) here with your version
and system filled in. **Export diagnostics** on the same screen saves a zip you can drag into the report: it has
Ren'Kan's logs with your user name, email addresses and anything that looks like a password removed. The logs can
name your games, but hold no game files or saves.

## About this repository

This repository only hosts Ren'Kan's release files. Ren'Kan's source code is not public.
