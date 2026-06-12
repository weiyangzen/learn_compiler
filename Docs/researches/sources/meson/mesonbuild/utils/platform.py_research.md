# Research: sources/meson/mesonbuild/utils/platform.py

## Purpose
Provides platform-specific low-level utilities, mainly directory locking and absolute/rooted path detection.

## Important APIs/Data Structures
`DirectoryLockAction` defines `IGNORE`, `WAIT`, and `FAIL`. `DirectoryLockBase` stores lock path and policy. Platform-specific `DirectoryLock` implementations use `msvcrt.locking` on Windows and `fcntl.flock` on POSIX. `path_has_root` detects rooted paths.

## Control Flow
Entering a lock opens the lock file and either blocks or attempts nonblocking exclusive locking depending on the action. Lock acquisition failures are ignored only for `IGNORE` or optional cases; otherwise they raise `MesonException`. Exiting unlocks and closes the file.

## Dependencies
Uses `mlog`, `MesonException`, `enum`, `os`, `sys`, and platform modules `msvcrt` or `fcntl`.

## Integration Points
Used wherever Meson needs to guard build or source directories against concurrent operations. `path_has_root` supports path validation, especially on Windows Python versions with changed `isabs` behavior.

## Risks
Lock behavior differs across platforms. Optional lock failures can silently continue. Windows root-relative paths need custom handling because Python 3.13 changed `os.path.isabs` semantics.

## Test/Build Signals
Tests should exercise lock acquisition, nonblocking failure, ignore behavior, optional behavior, cleanup on exit, and rooted path detection for POSIX, drive-qualified, root-relative, and UNC-like paths.
