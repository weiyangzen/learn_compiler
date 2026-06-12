# Research: sources/rust/src/tools/miri/src/shims/windows/env.rs

## Purpose

This file implements Windows environment, current-directory, process id, user-profile, and temp-path shims for Miri. It stores a target Windows environment map and exposes selected Win32 wide-string APIs.

## Important APIs and Data Structures

- `WindowsEnvVars` owns a `FxHashMap<OsString, OsString>` of environment variables.
- `WindowsEnvVars::new` initializes the map from machine setup, and `get` supports interpreter environment lookup.
- `GetEnvironmentVariableW`, `GetEnvironmentStringsW`, `FreeEnvironmentStringsW`, and `SetEnvironmentVariableW` implement environment query/enumeration/free/update.
- `GetCurrentDirectoryW` and `SetCurrentDirectoryW` bridge to host current-directory APIs with isolation checks.
- `GetCurrentProcessId` returns Miri's synthetic process id.
- `GetUserProfileDirectoryW` supports `CURRENT_PROCESS_TOKEN` and uses host user directories.
- `GetTempPathW` writes the host temp directory path.

## Control Flow

Environment variable lookup reads a wide name, checks the map, writes the value into a caller buffer with Windows buffer-size semantics, or sets `ERROR_ENVVAR_NOT_FOUND`. `GetEnvironmentStringsW` builds a double-null-terminated wide environment block from `name=value\0` entries allocated as runtime memory; `FreeEnvironmentStringsW` deallocates it. `SetEnvironmentVariableW` rejects null/empty/`=` names, removes an entry when value is null, or inserts the read wide value.

Current-directory getters/setters reject isolated operations, translate paths from/to wide strings, call `std::env`, and map host errors to Windows last-error state. `GetUserProfileDirectoryW` checks no isolation, requires token `-4`, writes the home directory path, always updates the size pointer, and returns `ERROR_INSUFFICIENT_BUFFER` or `ERROR_BAD_USER_PROFILE` on failure. `GetTempPathW` writes `env::temp_dir()` with standard Windows buffer-size handling.

## Dependencies

The file depends on Miri Windows wide-string/path helpers, `windows_check_buffer_size`, last-error handling, target OS assertions, isolation mode, runtime memory allocation/deallocation, `directories::UserDirs`, host `std::env`, and Windows constant evaluation through `eval_windows`.

## Integration Points

Windows foreign item dispatch calls these methods for Kernel32/Userenv-style APIs. Machine environment initialization stores `WindowsEnvVars`, while interpreter environment reads use `get`. The APIs integrate with target memory through wide strings and with Miri's isolation policy for host-dependent directory/profile/temp queries.

## Risks

Environment variable semantics use `OsString` map keys and may not fully model Windows case-insensitivity or special `=C:` variables. Several APIs expose host paths, so isolation handling is critical. `SetCurrentDirectoryW` changes the host process current directory for the Miri run, which can affect later relative host operations. `GetUserProfileDirectoryW` only supports `CURRENT_PROCESS_TOKEN`. Buffer-size conventions differ between APIs, so `windows_check_buffer_size` cannot be used for all of them.

## Test and Build Signals

Build signals are successful Windows-target Miri compilation with helper imports. Runtime signals include wide environment get/set/delete/enumeration/free tests, not-found last-error behavior, current-directory get/set with and without isolation, stable process id return, user-profile buffer-size behavior, temp-path buffer-size behavior, and leak-free deallocation of environment blocks.
