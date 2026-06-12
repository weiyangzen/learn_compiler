# Research: sources/make/src/w32/compat/dirent.c

## Purpose

`w32/compat/dirent.c` implements a POSIX-like directory iteration API for non-MinGW Windows builds using Win32 file search APIs.

## Important APIs and Data Structures

- `opendir(const char *pDirName)` validates and opens a directory pattern.
- `readdir(DIR *pDir)` returns a reusable `struct dirent` filled from `WIN32_FIND_DATA`.
- `rewinddir(DIR *pDir)` resets enumeration.
- `seekdir(DIR *pDir, long nPosition)` rewinds and advances by repeated reads.
- `closedir(DIR *pDir)` closes the Win32 search handle and frees the `DIR`.
- The implementation relies on `DIR` and `struct dirent` from `w32/include/dirent.h`.

## Control Flow

`opendir()` validates null input, uses `stat()` to ensure the path exists and is a directory, copies the name into the `DIR` buffer, appends a slash if needed, appends `*`, and initializes the cookie and handle. `readdir()` starts with `FindFirstFile()` on the first call and `FindNextFile()` afterward, then maps Windows attributes to `DT_CHR`, `DT_DIR`, or `DT_REG`. `rewinddir()` closes the active handle and resets counters. `seekdir()` implements positioning by rewinding and iterating.

## Dependencies

The file depends on `<config.h>`, `sys/stat.h`, `errno.h`, Win32 `FindFirstFile`, `FindNextFile`, and `FindClose` through `dirent.h`. It is excluded under `__MINGW32__`, where system dirent support is used.

## Integration Points

This compatibility layer lets make's generic directory scanning code use `opendir()`/`readdir()` on Windows builds that lack a native dirent implementation.

## Risks

The directory name buffer is fixed to `NAME_MAX + 1`; long paths can overflow because `strcpy()` is used. Returned `struct dirent` storage is owned by the `DIR` and overwritten on each `readdir()`. `seekdir()` is O(n) and has minimal error reporting. The implementation only reports a small subset of file types.

## Test and Build Signals

Signals include non-MinGW Windows builds, directory scans over files and directories, rewind/seek behavior, invalid pointer/cookie handling, long-path boundary testing, and compatibility with make's directory cache.
