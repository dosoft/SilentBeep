# SilentBeep

<p align="center">
  <img src="logo.png" alt="SilentBeep Logo" width="128" height="128">
</p>

<p align="center">
  <b>SilentBeep</b> — Keep your speakers awake
</p>

<p align="center">
  <a href="https://github.com/dosoft/SilentBeep/releases"><img src="https://img.shields.io/github/v/release/dosoft/SilentBeep" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <a href="https://github.com/dosoft/SilentBeep/releases"><img src="https://img.shields.io/github/downloads/dosoft/SilentBeep/total" alt="Downloads"></a>
  <a href="https://dosoft.github.io/SilentBeep/"><img src="https://img.shields.io/badge/Website-visit-blue" alt="Website"></a>
  <a href="https://slint.dev"><img src="https://img.shields.io/badge/Made%20with-Slint-2379f4" alt="Made with Slint"></a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.ru.md">Русский</a>
</p>

SilentBeep is a Windows utility that prevents speakers from auto-sleeping by periodically emitting inaudible audio pulses.

## Why?

Many audio devices — wired or wireless — enter sleep mode or power off after a period of inactivity, causing delays when you need to play sound. This behavior is often driven by energy efficiency regulations that require devices to enter low-power standby mode after a reasonable time of inactivity.

SilentBeep keeps your audio device awake by playing ultra-low frequency pulses that are inaudible to humans.

## Features

- **Silent Operation** — uses frequencies below human hearing range (10 Hz by default).
- **System Tray** — runs in the background with a tray icon.
- **Auto-start** — optionally launch with Windows.
- **Customizable** — adjust interval, frequency, and duration, i18n, themes.
- **Device Selection** — choose which audio device to use.
- **Night Mode** — optionally pause beeps during specified nighttime hours.

## Download & Installation

1. Download `SilentBeep-win-Setup.exe` from the [Releases](https://github.com/dosoft/SilentBeep/releases) page.
2. Run the installer. It installs per-user into `%LocalAppData%\Programs\SilentBeep\` and requires no UAC prompt.
3. SilentBeep starts automatically once installed and from every Windows login (autostart is enabled by default; you can disable it in Settings).

Windows SmartScreen may warn about an unsigned publisher. Click **More info → Run anyway** to proceed.

If you are upgrading from SilentBeep 1.4.1 or earlier, run this installer manually once. It migrates autostart and removes the old Velopack executable payload while preserving settings and logs; later updates work in-app again.

On first launch, you'll hear a 3-note jingle indicating the app is working. The app will appear in your system tray.

## Usage

SilentBeep runs in the system tray:

- **Left-click** — toggle keep-alive pulses on/off.
- **Double-click** — open settings window.
- **Right-click** — open context menu (settings, updates, exit).

Configure pulse behavior, audio device selection, autostart, night mode, and view runtime status in the Settings window.

## Auto-Updates

SilentBeep checks a Minisign-signed update feed every 6 hours in the background (the first check happens 30 seconds after startup). It reads both the GitHub Pages mirror and the GitHub Releases assets and uses the highest version, so a stale mirror cannot hide a newer release.

You can also check manually from the tray menu or Settings. When a new version is available, choose **Download and install**; only then is the installer downloaded, verified, and launched. The installer closes and restarts the app automatically.

Automatic update checking can be disabled in Settings. Even when enabled, updates are **never downloaded or applied without your explicit action**.

## Troubleshooting

**I don't hear anything when the app starts**

The startup jingle plays on the selected audio device. If you don't hear it, check that the correct device is selected in Settings.

**The pulse is audible**

- Lower the frequency to 5–10 Hz.
- Reduce the duration to 1–5 ms.

**App isn't keeping my speakers awake**

- Check that **Enabled** is turned on in Settings.
- Verify the correct audio device is selected.
- Try reducing the interval to a lower value for testing.

## Configuration & Logs

Settings are stored in `%APPDATA%\SilentBeep\config.json`. This file is intentionally placed in the roaming profile (not the install directory), so it survives uninstall and reinstall. You can edit it manually, but using the settings window is recommended.

Log files are written to `%LocalAppData%\SilentBeep\logs\` and rotated daily (up to 7 days kept). Include them when reporting issues.

## Privacy

SilentBeep does **not** collect any telemetry, analytics, or usage data.

The app makes outbound network requests only for one purpose: checking the signed update feed (`dosoft.github.io/SilentBeep` and the GitHub Releases assets) every 6 hours for new versions. Only anonymous HTTP(S) traffic is used — no user-identifiable information is sent.

## System Requirements

- Windows 10 or later. Dark tray-menu coloring is unavailable before Windows 10 version 1903 (build 18362); those versions keep the classic light menu.

## Support

If you find SilentBeep useful and want to support its development, you can:

- ⭐ **Star the repository** on GitHub — it helps others discover the project
- 💰 **Donate via PayPal** — [https://paypal.me/olegda](https://paypal.me/olegda)
- 💰 **Donate via USDT (TRC20)** — `TH1EKSqqK8EqGtfjpVbGi9YWjqpqy2rC7h`
- 💰 **Donate via TON** — `UQDIDJxzNDWlkv2ZQl6nxourhU7nwlBkErXDE3W7wJkJ_dGf`

Your support helps keep the project alive and motivates further development!

## License & Support

SilentBeep is licensed under the [MIT License](LICENSE).

If you encounter issues or have suggestions, please [open an issue](https://github.com/dosoft/SilentBeep/issues).
