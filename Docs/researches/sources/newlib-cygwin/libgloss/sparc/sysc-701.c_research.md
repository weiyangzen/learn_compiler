# Research: sources/newlib-cygwin/libgloss/sparc/sysc-701.c

## Purpose
This file provides the C portion of SPARClet 701 syscall support not embedded in `crt0-701.S`.

## Important APIs/Data Structures
It exports `fstat`, `isatty`, `getpid`, `kill`, `lseek`, and `sbrk`. It uses `errno`, `ENOSYS`, `EBADF`, `struct stat`, `off_t`, and linker symbol `end`.

## Control Flow
Unsupported calls set `errno` and return `-1` where appropriate. `isatty` rejects negative descriptors with `EBADF` and returns true for descriptors 0 through 2. `getpid` returns 1, `kill` returns success without action, and `sbrk` advances a static heap pointer from `end`.

## Dependencies
It includes `<sys/types.h>`, `<sys/stat.h>`, and `<errno.h>`, and depends on the linker-provided `end` symbol.

## Integration Points
Together with `crt0-701.S`, this gives `libsplet701.a` enough syscall surface for newlib programs on SPARClet 701.

## Risks
The filesystem and seek calls are placeholders. `sbrk` has no memory bounds check, and `kill` does not actually terminate or signal anything.

## Test/Build Signals
Build signals are C compilation and link resolution of `end`. Runtime tests should verify stdio behavior, errno for unsupported calls, and heap allocation boundaries.
