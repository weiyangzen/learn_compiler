# Research: sources/pkgconf/libpkgconf/win-dirent.h

## Purpose
`win-dirent.h` vendors a Windows/MSVC-compatible dirent implementation so code using `opendir`, `readdir`, `closedir`, `rewinddir`, and sorting helpers can compile outside POSIX environments.

## Important APIs/data structures
It defines `DIR`, `dirent`, `_WDIR`, `_wdirent`, file-type macros such as `DT_REG` and `DT_DIR`, compatibility permission macros, and static implementations of `opendir`, `readdir`, `readdir_r`, `closedir`, `rewinddir`, `scandir`, `alphasort`, `versionsort`, and `strverscmp`, plus wide-character variants.

## Control flow
`opendir` converts a multibyte directory path to wide characters and delegates to `_wopendir`. `_wopendir` builds an absolute search pattern ending in `*`, opens it with `FindFirstFileExW`, and caches the first result. Readdir calls advance through `FindNextFileW`, convert names back to multibyte strings, and populate POSIX-like fields. Close releases the Windows search handle and allocated pattern. Sorting helpers compare entry names.

## Dependencies
The header depends on Windows API headers, wide-character conversion functions, C runtime allocation/stat/errno support, and compatibility shims for older MSVC versions.

## Integration points
`stdinc.h` includes this file for `_WIN32` non-MinGW builds. `pkg.c` directory scanning can then use POSIX-style dirent APIs uniformly.

## Risks
All functions are static in a header, so warning suppression and duplicate definitions are intentional. Windows cannot faithfully represent sockets, symlinks, or block devices through these macros. Filename conversion failures produce placeholder entries rather than stopping iteration.

## Test/build signals
Signals require Windows/MSVC builds: directory open/read/rewind/close, Unicode names, long names near `PATH_MAX`, permission errors mapped to `errno`, `scandir` sorting, and pkgconf package directory scanning through this shim.
