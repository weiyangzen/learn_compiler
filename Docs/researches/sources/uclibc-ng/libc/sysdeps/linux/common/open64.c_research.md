# Research: sources/uclibc-ng/libc/sysdeps/linux/common/open64.c
## Purpose
Implements the uClibc Linux wrapper for large-file open.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include open, openat.
Notable symbols/macros detected in this file:
- `open64`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `_lfs_64.h`
- `sys/syscall.h`
- `fcntl.h`
- `stdarg.h`
- `cancel.h`
- kernel syscall numbers: `__NR_open`, `__NR_openat`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_open`, `__NR_openat`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
