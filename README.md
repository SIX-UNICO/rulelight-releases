# Rulelight

Rulelight is an offline-first desktop rules reference for tabletop role-playing games from SIX UNICORNS SRL.

## Windows x64 downloads

[Download the latest release](https://github.com/SIX-UNICO/rulelight-releases/releases/latest). Choose the setup executable for a per-user installation or extract the entire portable ZIP. Press Ctrl+Shift+K to open Rulelight.

## Upgrading

From version 0.3.0, Settings → About shows when a newer version is out, and Download opens its release page. Rulelight never downloads or installs updates itself. To upgrade, run the new setup, or replace the portable folder with the new one. Your favorites, Spotlight, imported books, linked notes and settings are kept.

Version 0.2.0 can't install newer versions itself. Download and run the latest setup once to upgrade.

## Verify the download

Download SHA256SUMS.txt from the same release. Run `Get-FileHash -Algorithm SHA256 .\Rulelight-<version>-win-x64-setup.exe` in PowerShell, using your actual filename, and compare the result with the published checksum.

Releases may be unsigned. Windows may then show an unknown publisher or SmartScreen warning.

This repository contains public release artifacts and notes only.
