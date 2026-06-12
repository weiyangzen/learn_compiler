# Research: sources/make/src/w32/include/dirent.h

## Purpose

`w32/include/dirent.h` declares a Windows-compatible dirent interface for builds without MinGW's native dirent support, while deferring to MinGW when available.

## Important APIs and Data Structures

- When `__MINGW32__` is defined, the header includes Windows headers and then `#include_next <dirent.h>`.
- Non-MinGW builds define `NAME_MAX`, `__DIRENT_COOKIE`, `DT_*` file type constants, `struct dirent`, and `DIR`.
- `DIR` stores a validation cookie, Win32 find handle, entry count, wildcard path buffer, and reusable return entry.
- Prototypes cover `opendir()`, `readdir()`, `rewinddir()`, `closedir()`, and `seekdir()`.

## Control Flow

The header contains conditional compilation rather than runtime flow. It selects native MinGW declarations or the local compatibility ABI implemented by `w32/compat/dirent.c`.

## Dependencies

Non-MinGW mode depends on `<windows.h>`, `<limits.h>`, `<sys/types.h>`, and C runtime types such as `ino_t`. The implementation expects `d_name` to be the last field because make's directory code assumes that layout.

## Integration Points

This header is consumed by the Windows directory compatibility implementation and by make code that expects POSIX-style directory traversal.

## Risks

The `DIR` path buffer is limited by `NAME_MAX`, which is smaller than many modern Windows paths. Only `DT_CHR`, `DT_DIR`, and `DT_REG` are populated by the implementation. The `include_next` path depends on compiler include ordering.

## Test and Build Signals

Signals include MinGW builds using system dirent, MSVC/non-MinGW builds using the local ABI, directory scans through generic make code, and compile checks for file type constants expected by shared directory logic.
