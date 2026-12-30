# DigiScan — Windows Releases

Official Windows 10/11 (64-bit) installer releases, setup documentation, and bug reports for **DigiScan** — STINL's Certificate OCR & `verify.gov.kh` Verification Desk.

| Quick Links | |
| --- | --- |
| **Download Installer** | [Latest Release (`DigiScan_Setup_v4.0.1.exe`)](https://github.com/Hangsovoleak/digiscan-releases/releases/latest) |
| **Installation Guide** | [Step-by-Step Windows Guide (with screenshots)](https://hangsovoleak.github.io/digiscan-releases/) |
| **Report a Bug** | [Open a Windows Bug Report](https://github.com/Hangsovoleak/digiscan-releases/issues/new?template=windows-bug.yml) |

## Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Disk Space:** At least **815.8 MB** free
- **Permissions:** No Administrator password or Python installation required

## Quick Start

1. Open [Releases (latest)](https://github.com/Hangsovoleak/digiscan-releases/releases/latest) and download **`DigiScan_Setup_v4.0.1.exe`** (244 MB). You can ignore `SHA256SUMS.txt`.
2. If Microsoft Edge warns *"isn't commonly downloaded"*, do **not** click the trash icon. Click **`...` → Keep → Show more → Keep anyway**.
3. If Windows SmartScreen appears, click **More info → Run anyway**.
4. Run the setup wizard using the default options (keep **Create a desktop shortcut** and **Launch DigiScan** checked).
5. When the black console window opens, **minimize it** — closing it stops DigiScan. Your browser will open automatically at `http://127.0.0.1:8765`.

For screenshots of every step, follow the **[Windows Installation Guide](https://hangsovoleak.github.io/digiscan-releases/)**.

## Troubleshooting

> [!WARNING]
> **Red Verification Error Box (`HTTP 429`):**
> - Click the black **`Retry Verification`** button inside the red box.
> - If it still fails, wait **1–2 minutes** and click **`Retry Verification`** again (`verify.gov.kh` may temporarily limit requests).
> - If the error keeps appearing, **wait for the next update from the developer**. Newer installers install directly over `v4.0.1` without losing your logs.

> [!TIP]
> **Sending Bug Logs Safely:**
> Click **Export Bug Log** at the bottom of DigiScan to download a sanitized `digiscan-diagnostics-*.zip` file, then attach it to a [Windows Bug Report](https://github.com/Hangsovoleak/digiscan-releases/issues/new?template=windows-bug.yml).
> Never paste raw certificate text or screenshots showing full `verify.gov.kh` URLs with `?key=` tokens publicly.

## Updating

When a new version is released, download the latest `DigiScan_Setup_vX.Y.Z.exe` from [Releases (latest)](https://github.com/Hangsovoleak/digiscan-releases/releases/latest) and run it directly over your existing installation — your logs are preserved.

---

*Science, Technology and Innovation National Laboratory (STINL)*
