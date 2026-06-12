# Research: sources/uclibc-ng/libc/sysdeps/linux/common/epoll_pwait.c
## Purpose
Implements uClibc support code for epoll wait with signal mask.

## Important APIs/Data Structures
The exported symbols are ordinary C functions or weak hooks rather than simple `_syscallN` macro expansions.
Notable symbols/macros detected in this file:
- `L_epoll_pwait`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `epoll.c`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
