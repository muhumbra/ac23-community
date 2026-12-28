# Installation

The public alpha is available. See the [complete installation guide](https://wrighty.dev/install/) for current instructions.

1. Download `ac23.exe` from the [project download page](https://wrighty.dev/download/) or official [GitHub Releases page](https://github.com/muhumbra/ac23-community/releases).
2. Save it in a folder where you can easily find it. No installer is needed.
3. Verify the download checksum and read the [Windows security warning](https://wrighty.dev/install/#windows-security-warning) before opening the executable. On the first run, select your existing original game installation folder when prompted. It must contain the required DAT files, including `portal.dat`, `cell_1.dat` and `highres.dat`.
4. A fresh install starts fullscreen at your desktop resolution. The first intro plays after the game data loads; subsequent playbacks can be skipped. Choose a compatible server and sign in using your own server account.

Requirements: Windows 10/11 x64, a Direct3D 11-capable GPU and current graphics drivers. Minimum and recommended performance specifications are not yet established.

## Updating

Close AC23 and replace the old executable with the new one. Settings are stored separately under `%LOCALAPPDATA%\ac23`. Keep a previous working executable if you want to roll back.

## Verify the download

Compare the SHA-256 checksum published with the release to the output of this PowerShell command:

```powershell
Get-FileHash .\ac23.exe -Algorithm SHA256
```

A matching hash verifies that the file matches the release asset, not the identity or trustworthiness of its publisher. Windows may warn about an unsigned or unfamiliar executable. Do not disable security protections; check the download source and contact the project if you are unsure.

## Troubleshooting

- If the game data cannot be opened, check that you selected the original installation folder, not an individual DAT file.
- If startup or rendering fails, check graphics driver updates and report the exact error.
- Press F1 for diagnostics, F9 for a local bug capture, F10 for clean screenshot mode and Print Screen to save a PNG. See the [player guide](https://wrighty.dev/guide/) for details. Review and sanitize evidence before sharing.

[Report a problem](https://github.com/muhumbra/ac23-community/issues/new/choose). Do not upload original game files, passwords or raw network captures.
