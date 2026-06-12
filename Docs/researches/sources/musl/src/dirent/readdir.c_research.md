# Research: sources/musl/src/dirent/readdir.c

## Purpose
Implements the `readdir` directory API, bridging POSIX `DIR` operations to file descriptors, kernel directory reads, sorting helpers, or stream position state.

## Important APIs/Data Structures
The primary C symbols defined here are `readdir`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 28 source lines, so its build footprint is small within this subset.

## Control Flow
The function operates on musl's private `DIR` structure or a directory file descriptor, performs validation/allocation/syscall work as needed, and updates stream buffer, lock, or offset state before returning. Notable calls include `__syscall`, `syscall`, `readdir`.

## Dependencies
Direct includes: `dirent.h`, `errno.h`, `stddef.h`, `__dirent.h`, `syscall.h`. It depends on musl syscall wrappers for kernel interaction.

## Integration Points
Exports or defines `readdir` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Directory stream code is sensitive to `d_reclen`, buffer offsets, `errno` preservation, and concurrent access through locks.

## Test/Build Signals
Run directory traversal tests covering empty directories, long names, sorting, telldir/seekdir, fd ownership, close behavior, and errno preservation.
