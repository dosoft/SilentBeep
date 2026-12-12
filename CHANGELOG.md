# Changelog

All notable changes to SilentBeep are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

_No unreleased changes yet._

## [2.0.0] - 2026-12-12

### Breaking
- Replace Velopack packaging and updates with a smaller per-user NSIS installer and a Minisign-signed update feed; version 1.4.2 migrates existing installations automatically.

### Changed
- Redesigned the Settings window.

### Fixed
- Match the tray context menu colors to the selected light or dark theme (dark menus on Windows 10 are best-effort).
- Persist autostart setting changes so they survive restart.
- Fix stale or partially replaced updates being offered as ready to install.
- Restore keyboard focus and Space/Enter activation for the main Pause/Resume button in Settings.
- Clean up broken legacy Velopack shortcuts and stale uninstall registration during migration.
- Allow retrying an update without restarting the app after the installer fails to start.
- Fix a stale update mirror hiding newer releases.
- Fix rare hangs when closing Settings while audio devices connect or disconnect.

## [1.4.2] - 2026-12-12
### Changed
- Find and install NSIS-signed updates (2.0.0 and later) in addition to Velopack ones, migrating existing installations to the new installer automatically.

## [1.4.1] - 2026-11-23
### Fixed
- Minor visual rough edges in the Settings window and update notifications.

## [1.4.0] - 2026-11-23
### Changed
- Rewrote the application in Rust (Slint UI, Win32/WASAPI, Velopack) replacing the C#/Avalonia implementation; same features, config, and update compatibility — measurements versus the C# build show a ~66% smaller executable (11.2 MB vs 32.6 MB), ~74% lower Working Set and ~95% lower private memory at idle, and ~62% faster Settings startup (404 ms vs 1054 ms).

## [1.3.2] - 2026-09-29
### Changed
- Migrated from WPF/WPF-UI to Avalonia with Native AOT; measurements versus WPF 1.3.1 show a 59% smaller installer, 63% faster Settings startup, and 31% lower Working Set usage.
- Show a tray notification when a manual update check finds no updates.
- Reworked settings rows into compact cards, enabled the Windows system accent color.

### Fixed
- Prevented duplicate launches from crashing while the first instance owns the app and log file.
- Prevented an exception when selecting an output device while an unavailable device is listed.

## [1.3.1] - 2026-08-02
### Changed
- The "device unavailable" tray balloon is now shown once per unavailable streak instead of repeating on every scheduled beep.

## [1.3.0] - 2026-08-02
### Changed
- Replaced hand-rolled PCM generation with NAudio.
- Replaced custom `FileLoggerProvider` with `NReco.Logging.File`.

### Added
- Config is logged on start/reconfigure.
- Active audio devices are logged on startup.

### Fixed
- `deviceId` from config is now logged on beep failure.

### Removed
- Noisy `TrayWindow`/`RefreshMenuTexts` info logs.

## [1.2.1] - 2026-08-02
### Fixed
- Fixed empty device name in the tray "device unavailable" notification.
- Tray tooltip now reflects the device-unavailable state.

## [1.2.0] - 2026-05-11
### Added
- Added GitHub and donation links to Settings.

## [1.1.4] - 2026-05-11
### Fixed
- Fixed GitHub Pages update feed publishing in the release workflow.
- Fixed update notifications not refreshing the tray icon immediately.
- Fixed release notes scrolling inside Settings.
- Open Settings when clicking an update-available tray notification.
- Made available updates visible at the top of Settings.

## [1.1.3] - 2026-05-11
### Changed
- Enabled Windows autostart by default for new installations.

## [1.1.2] - 2026-05-11
### Fixed
- Fixed update feature

## [1.1.1] - 2026-05-10
### Fixed
- Fixed asymmetric margins in settings window
- Pinned scrollbar to right edge of settings window

## [1.1.0] - 2026-05-07
### Added
- Added USDT (TRC20) donation option in README
- Added badges for different states (update available, pause)
- Added grayscale night mode icon

### Fixed
- Fixed GDI handle leak when changing tray icon — previous icon is now disposed before assigning new one
- Fixed autostart setting being lost after reinstall or update — now saved to config and restored on startup
- Fixed small logo in settings window — cropped logo.png to remove empty space

## [1.0.5] - 2026-05-06
### Fixed
- Fixed startup jingle

## [1.0.4] - 2026-05-06
### Changed
- Added "Download and Install" button in settings to manually download and install updates
- Added tray icon badge (orange dot) when an update is available
- Added balloon notification when an update is available
- Release notes now show all versions from current to latest (plain text format)
- Renamed "Restart to Update" to "Download and Install" for clarity

## [1.0.3] - 2026-05-05
### Fixed
- Fixed tray icon not updating correctly when enabling/disabling the scheduler (ObjectDisposedException)

## [1.0.2] - 2026-04-27
### Added
- Display release notes in update section when an update is available (expandable section in settings)

## [1.0.1] - 2026-04-27
### Changed
- Small optimizations and code cleanup

## [1.0.0] - 2026-04-25
### Added
- Tray utility that keeps speakers awake with inaudible pulses
- Night mode: optionally pause beeps during specified nighttime hours
- Auto-updates from GitHub Releases (silent, applied on next launch)
- Windows autostart
- Graceful handling of system sleep/resume (scheduler re-aligns after wake)
- Localized UI in English and Russian with auto-detection and manual switcher
- Theme switcher (System / Light / Dark) with automatic detection of Windows theme
















