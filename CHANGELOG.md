# Changelog

## 5.4.4

### Fixed

- **Linux: clang library links again against engine cross toolchains** — the Linux clang build (`ubuntu-latest-clang`) is built on ubuntu-22.04 with clang 14 and libc++ 14, as it was up to 5.3.1. Builds 5.4.2 and 5.4.3 came from a newer distro and referenced `__isoc23_strtoll` (glibc 2.38) and `std::__hash_memory` (libc++ 19), which are missing from the Unreal Linux sysroots and failed to link. CI now rejects the library if it references such symbols. No library source changes.

## 5.4.3

### Fixed

- **Non-ASCII writable paths** — the log file and SQLite database are now created correctly when the persistent directory contains non-ASCII characters (e.g. a user name with accents or CJK characters). Paths are handled as UTF-8 on all platforms, and Windows reads `LOCALAPPDATA` as a wide string.
- **Database initialization** — a failed persistent-path lookup or directory creation now disables the store instead of continuing with a broken path; directory creation uses `create_directories` with error codes instead of throwing.
- **Linux: missing `HOME`** — no longer crashes when `HOME` is unset; falls back to a relative `GameAnalytics` directory, matching macOS.
- **Database size** — `getDbSizeBytes` now uses `std::filesystem::file_size` and returns `-1` when the file is missing instead of a bogus value.

## 5.4.2

### Fixed

- **Linux: build used -fPIC**
- **Windows: cpu model detection has been improved**
- **Windows: windows version is now more reliable**

## 5.4.1

### Fixed

- **Remote configs caching** — fixed cached configs being re-downloaded on every launch instead of reused across sessions.
- **Remote configs listeners** — fixed a possible crash when adding or removing a listener during session start.
- **Custom fields** — fixed one invalid field dropping all other custom fields on the event.
- **Resource leaks** — fixed curl handle and header list leaks, and a per-event socket leak on Linux.

## 5.4.0

### Added

- **Remote configs listener in the C API** — New `gameAnalytics_configureRemoteConfigsListener()` with `GARemoteConfigsListener` callback, making remote configs notifications usable from managed runtimes (e.g. Unity P/Invoke). Single listener; re-registering replaces it, `NULL` unregisters.

### Changed

- **Windows: static builds now use the dynamic MSVC runtime (`/MD`)** — All Windows builds (static and shared) now compile against the DLL runtime instead of `/MT` for static builds, matching what Unreal Engine and most consumers require. **Breaking for consumers linking the static library with `/MT`**: upgrading will produce an LNK2038 RuntimeLibrary mismatch; switch your project to `/MD` (`MultiThreadedDLL`).

## 5.2.0

### Added

- **Shared library support** — The SDK can now be built as a shared library (`.dll`/`.so`/`.dylib`) via `-DGA_SHARED_LIB=ON` (or `--shared` in `setup.py`). Primarily aimed at Unity native plugin usage.
- **Fully exported C extern API** — All `GameAnalyticsExtern` functions now carry the correct `GA_API` export/import macro (`__declspec(dllexport)` on Windows, `__attribute__((visibility("default")))` on Linux/macOS).
- **New exported C API functions**: `gameAnalytics_configureBuildPlatform`, `gameAnalytics_configureCustomLogHandler` (with `GALogHandler` callback and `GALoggerMessageType` enum), `gameAnalytics_disableDeviceInfo`.
- **Shared library sample** — New `sample_shared/` project demonstrating shared lib integration.
- **`setup.py` `--shared` and `--compiler` flags** — Linux builds can now select `gcc` or `clang`; all platforms support `--shared` to produce a shared library.
- **Null-safe C string handling** — All extern functions guard against null `const char*` inputs via a `safeString()` helper, preventing crashes from managed runtimes (e.g. Unity P/Invoke).
- **Cross-platform `ga_strndup`** — Replaced POSIX-only `strndup` with a portable implementation, fixing MSVC/Windows compilation.

### Fixed

- **Linux: infinite signal loop freeze** — Signal handlers now store per-signal previous handlers in a per-signal array instead of a single shared variable, preventing re-entrant signal delivery from looping infinitely when an exception is raised.
- **macOS: equivalent signal handler isolation** — Same signal handler fix applied to the macOS platform layer.
- **Windows MSVC runtime library** — Switched to the `CMAKE_MSVC_RUNTIME_LIBRARY` CMake abstraction (replaces manual `/MD`/`/MT` flags), correctly handling Debug/Release and static/shared runtime selection.


# 5.1.0

### Added

- **Previous session time**: functionality to get the last session time

### Fixed

- **Playtime Metrics**: Fixed annotations for session time and total session time
- **MacOS**: GPU model detection

## 5.0.0

### Added

- **Remote Configs With JSON**: Remote Configs now support JSON values, allowing for more complex configurations.
- **Playtime Metrics API**: Introduced new API to get total playtime and playtime in the current session.

## 4.1.1

### Added

- added `getUserId()` and `getExternalUserId()` functions.

### Fixed

- fixed linux compilations issues with clang 18.X version
- fixed progression event will now correctly send value

## 4.1.0

### Added

- **Boot Time in Milliseconds**: Boot time now reported in milliseconds for precise performance metrics.

### Fixed

- **Design Event Values**: Improved the consistency of design event value handling, ensuring more accurate data delivery.
- **Local Cache Path**: Refined the local cache path configuration to automatically use the default writable path, streamlining setup by making `configureWritablePath` optional.
- **Verbose Logging**: more logs are not visible when verbose logging is enabled.

---------

## Older deprecated versions

**4.0.0**

* updated to C++17
* refactored the code base
* rewritten GA thread logic
* rewritten build scripts
* changed user id logic to always use randomized id (except if custom id is set)
* replaced usage of unsafe cstrings and functions with safer alternatives
* replaced RapidJson with ModernJson
* removed Tizien support
* added SDK init event
* added health event
* added external user id
* safer handling of device properties retrieval
* added exception handling
* improved stability
* various bug fixes

**3.2.6**
* changed event uuid field name

**3.2.5**
* added event uuid to events sent

**3.2.4**
* fixed progression tries bug
* fixed max path length for configure writable path method

**3.2.3**
* added error events to be sent for invalid custom event fields used
* added optional mergeFields argument to event methods to merge with global custom fields instead of overwrite them

**3.2.2**
* fixed missing custom event fields for when trying to fix missing session end events

**3.2.1**
* added option to use custom log handler

**3.2.0**
* added global custom event fields function to allow to add custom fields to events sent automatically by the SDK

**3.1.3**
* added functionality to force a new user in a/b testing without having to uninstall app first, simply use custom user id function to set a new user id which hasn't been used yet

**3.1.2**
* fix to custom event fields

**3.1.1**
* small fixes to shared libraries

**3.1.0**
* added custom event fields feature

**3.0.8**
* updated client ts validator

**3.0.7**
* removed memory info from automatic crash reporting

**3.0.6**
* added disable device info method

**3.0.5**
* added godot to version validator

**3.0.4**
* removed gender, birth year and facebook methods
* updated curl and openssl libraries

**3.0.3**
* A/B testing fixes

**3.0.2**
* remote configs fixes

**3.0.1**
* various bug fixes

**3.0.0**
* command center is now called remote configs
* A/B testing support added

**2.1.9**
* fixes to command center

**2.1.8**
* error reporting improved

**2.1.7**
* bug fix to too large log files

**2.1.6**
* added check if log files and database can't be created

**2.1.5**
* refactored code for singleton classes

**2.1.4**
* fixed hanging background thread after closing application
* progression event bug fix

**2.1.3**
* removed std::string from the SDK

**2.1.2**
* thread fixes
* dll freeze bug fix

**2.1.1**
* thread fixes

**2.1.0**
* added automatic error reporting
* added enable/disable event submission

**2.0.4**
* fixed business event validation

**2.0.3**
* fixed shutdown issues

**2.0.2**
* fixed thread hanging on shutdown

**2.0.1**
* added command center functions to extern interface

**2.0.0**
* added command center functionality

**1.4.6**
* fixes for occasional crashes when shutting down
* fixes crashes on UWP

**1.4.5**
* fixes for Linux interface

**1.4.4**
* bug fix to events thread stopping and not starting again

**1.4.3**
* added custom dimensions to design and error events
* added GAState zero initialisation of fields
* fixed linux build script

**1.4.2**
* fixed session length bug
* fixed to not allow adding events when not in a session

**1.4.1**
* renamed onStop function to onSuspend
* added a onQuit function

**1.4.0**
* updated to new logging library (windows, osx, linux)
* added precompiled GameAnalytics libraries

**1.3.8**
* small correction to use int instead of double for session num

**1.3.7**
* https fix in curl library for mac

**1.3.6**
* bug fix for end session when using manual session handling

**1.3.5**
* session length precision improvement

**1.3.4**
* custom user id bug fix

**1.3.3**
* bug fix to dupplicate logs send to console (windows, mac, linux)

**1.3.2**
* added OS version, device model and device manufacturer to event (windows, mac)

**1.3.1**
* added support for Linux
* logging initialisation updated for windows and mac (windows, mac)

**1.3.0**
* added support for Tizen

**1.2.4**
* removed unused files

**1.2.3**
* fixed build script for UWP
* changed persistent path for UWP

**1.2.2**
* fixed issue with onstop method

**1.2.1**
* possible to set custom dimensions and demographics before initialise

**1.2.0**
* added UWP support

**1.1.1**
* fix to empty user id

**1.1.0**
* switched to use curl as network library

**1.0.1**
* fix for empty user id in events

**1.0.0**
* Initial version with Windows and Mac OS X support