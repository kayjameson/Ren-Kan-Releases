# Ren'Kan: Linked Library

Ren'Kan keeps your Ren'Py games, their saves and their details in one library that syncs between Windows, macOS
and Linux through the cloud account you already use.

**Website and docs:** https://renkan.dev

## Download

Get the newest version from [Releases](https://github.com/kayjameson/Ren-Kan-Releases/releases/latest):

- **Windows (64-bit):** `RenKan-<version>-windows-x64.msi`
- **Mac with Apple silicon (M1 and later):** `RenKan-<version>-macos-arm64.zip`
- **Intel Mac:** `RenKan-<version>-macos-x64.zip`

After the first install, Ren'Kan updates itself from this page (Settings > About), never while a game is running.
Ren'Kan is free on desktop.

## These builds are not signed yet

Windows code signing and Apple notarization are not set up yet, so your computer will warn you the first time:

- **Windows:** SmartScreen says "Windows protected your PC". Choose **More info**, then **Run anyway**.
- **macOS:** unzip, drag Ren'Kan into Applications, then run this once in Terminal before opening it:

  ```
  xattr -dr com.apple.quarantine "/Applications/Ren'Kan.app"
  ```

## About this repository

This repository only hosts Ren'Kan's release files. Ren'Kan's source code is not public.
