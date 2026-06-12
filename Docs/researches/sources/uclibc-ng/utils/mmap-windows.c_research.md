# Research: sources/uclibc-ng/utils/mmap-windows.c

## Purpose
Provides a minimal Windows replacement for POSIX `mmap()` and `munmap()` for host-side utility builds.

## Important APIs/Data Structures
- Defines POSIX-like `PROT_*`, `MAP_*`, and `MAP_FAILED` constants.
- `mmap()` wraps `_get_osfhandle()`, `CreateFileMapping()`, and `MapViewOfFile()`.
- `munmap()` wraps `UnmapViewOfFile()`.
- `DWORD_HI`/`DWORD_LO` split 64-bit offsets when file-offset64 is enabled.

## Control Flow
`mmap()` validates protection/anonymous flag combinations, chooses Windows page protection and desired access flags, creates a file mapping for the requested end offset, maps a view at the requested offset/length, and returns `MAP_FAILED` on errors. `munmap()` unmaps the view.

## Dependencies
Depends on Windows headers, `<io.h>`, `_get_osfhandle`, and Win32 file mapping APIs.

## Integration Points
Used by utility code that expects POSIX mmap when built on Windows-like hosts.

## Risks
The file mapping handle from `CreateFileMapping()` is leaked after successful `MapViewOfFile()`, as the comment notes. `start` is ignored. Some invalid protection combinations may leave `flProtect` uninitialized if no read/write/exec bit is set. `munmap()` ignores length and errors.

## Test/Build Signals
Host builds on Windows should compile utilities requiring mmap. Tests should map files read-only/read-write/private, anonymous mappings, invalid flag combinations, and repeated map/unmap to expose handle leaks.
