# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-09-02

### Added
- **Auto Game Mode** (off by default, toggle in the tray menu): while a fullscreen app is in the
  foreground the profile is reverted to Default, and it is restored automatically a few seconds
  after the app closes or loses fullscreen. Intended for HDR games, which the SDR gamma LUT would
  otherwise distort. A fullscreen app is recognised when Windows' own fullscreen flag (the one
  that suppresses notifications) is raised, or when the foreground window has no title bar and
  covers its whole monitor. Any fullscreen app (including fullscreen video) triggers it.
- Manual actions win over Game Mode: applying the profile during a fullscreen session keeps it on
  for that session; reverting manually while paused means it is not auto-restored afterwards.
- Tray tooltip shows "Default (paused for fullscreen app)" while Game Mode has the profile paused.
- Opt-in diagnostic log (`HKCU\SOFTWARE\HDRGammaFix\DiagnosticLog = 1`) written to
  `%LOCALAPPDATA%\HDRGammaFix\diagnostic.log`, recording Game Mode decisions and every
  dispwin.exe run with exit code and duration.

### Fixed
- On Windows 11 the Settings app stays resident (suspended, window cloaked) after it is closed.
  The settings watchdog treated that as "Settings is open" and reapplied the profile every few
  seconds indefinitely, spawning dispwin.exe twice every 4 seconds. It now only reacts to a
  visible Settings window.

## [1.2.1] - 2026-08-28

### Changed
- Improved responsiveness and reliability when applying gamma profiles.
- Added configurable hotkeys and better support for everyday multi-monitor use.
- Monitor selections now stay accurate when displays are connected or disconnected.

### Fixed
- Prevented duplicate app instances and cleaned up stuck background processes.
- Improved error handling and high-DPI display support.

## [1.1.0] - 2025-09-26

### Added
- **Multi-Monitor Support**: Comprehensive support for multiple monitor setups
  - Automatic monitor detection using dispwin.exe output parsing
  - Individual monitor selection (Monitor 1, Monitor 2, etc.)
  - "All Monitors" option that applies profiles to every detected monitor
  - Monitor-specific profile application using `dispwin.exe -d [monitor]` commands
- **Notification Control**: Toggle balloon notifications on/off while retaining functionality
  - "Show Notifications" menu option with persistent setting
  - Registry-based preference storage for notification settings
- **Enhanced User Experience**:
  - Improved tray icon tooltips showing current monitor selection
  - Better error handling and fallback mechanisms
  - More informative notification messages with monitor context
  - Persistent monitor selection preferences across application restarts

### Fixed
- **Monitor Detection**: Replaced unreliable monitor testing with robust dispwin output parsing
- **All Monitors Logic**: Fixed issue where "All Monitors" only applied to single monitor
- **Null Reference Exception**: Fixed startup crash related to notification timer initialization
- **Menu Consistency**: Monitor submenu now shows even with single monitor for better UX

### Changed
- **Monitor Application Logic**: "All Monitors" now loops through each monitor individually instead of relying on batch files
- **Settings Storage**: All user preferences now stored in `HKCU\SOFTWARE\HDRGammaFix` registry key
- **Profile Application**: Enhanced dispwin.exe integration for more reliable monitor-specific operations

### Technical Improvements
- Better regex-based monitor parsing for more accurate detection
- Improved process execution with proper timeout handling
- Enhanced registry operations with better error handling
- More robust file path resolution for distributed applications

## [1.0.0] - 2025-04-09

### Added
- Initial release
- System tray icon with toggle functionality
- Keyboard shortcuts (Alt+F1 and Alt+F2)
- Start with Windows option
- Brief notification system
- Error handling for script execution