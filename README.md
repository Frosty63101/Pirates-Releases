# Pirates downloads

This repository holds the published downloads for Pirates, the board game. It has no source code. Each release is built, tested and uploaded here automatically.

**[Get the latest release](https://github.com/Frosty63101/Pirates-Releases/releases/latest)**

| File | For |
| --- | --- |
| `Pirates-Setup-<version>.exe` | Windows 10 and 11 (64-bit): installs the game |
| `Pirates-Desktop-Windows-x64-<version>.zip` | Windows 10 and 11 (64-bit): the same game with no install. Extract it, then run `Pirates.exe` |
| `pirates-relay-setup-<version>.sh` | The Internet relay for a Raspberry Pi or other Linux server. An installed relay updates itself from here |
| `SHA256SUMS.txt` | Checksums of every file above |

The Windows app is not code-signed, so SmartScreen warns the first time. Check the file against `SHA256SUMS.txt` (`certutil -hashfile <file> SHA256`), then choose **More info** and **Run anyway**.
