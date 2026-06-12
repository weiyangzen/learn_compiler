# Research: sources/uclibc-ng/libc/sysdeps/linux/common/getgid.c
## Purpose
Implements the uClibc Linux wrapper for real gid query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include getegid, getegid32, getgid, getgid32, getxgid.
Notable symbols/macros detected in this file:
- `getgid`
- `__NR_getgid`
- `getegid`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- kernel syscall numbers: `__NR_getegid`, `__NR_getegid32`, `__NR_getgid`, `__NR_getgid32`, `__NR_getxgid`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(getgid,getegid)`, `libc_hidden_def(getgid)`, `libc_hidden_def(getegid)`.
- Kernel integration is through `__NR_getegid`, `__NR_getegid32`, `__NR_getgid`, `__NR_getgid32`, `__NR_getxgid`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
