# Research: sources/uclibc-ng/libc/sysdeps/linux/common/getuid.c
## Purpose
Implements the uClibc Linux wrapper for real uid query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include geteuid, geteuid32, getuid, getuid32, getxuid.
Notable symbols/macros detected in this file:
- `getuid`
- `__NR_getuid`
- `geteuid`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- kernel syscall numbers: `__NR_geteuid`, `__NR_geteuid32`, `__NR_getuid`, `__NR_getuid32`, `__NR_getxuid`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(getuid,geteuid)`, `libc_hidden_def(getuid)`, `libc_hidden_def(geteuid)`.
- Kernel integration is through `__NR_geteuid`, `__NR_geteuid32`, `__NR_getuid`, `__NR_getuid32`, `__NR_getxuid`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
