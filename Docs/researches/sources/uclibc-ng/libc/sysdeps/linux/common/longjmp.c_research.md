# Research: sources/uclibc-ng/libc/sysdeps/linux/common/longjmp.c
## Purpose
Implements uClibc support code for nonlocal jump restore.

## Important APIs/Data Structures
The exported symbols are ordinary C functions or weak hooks rather than simple `_syscallN` macro expansions.
Notable symbols/macros detected in this file:
- `__libc_longjmp`
- `longjmp`
- `siglongjmp`
- `__libc_siglongjmp`
- `_longjmp`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `stddef.h`
- `setjmp.h`
- `signal.h`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(__libc_longjmp,__libc_siglongjmp)`, `strong_alias(__libc_longjmp,_longjmp)`, `weak_alias(__libc_longjmp,longjmp)`, `weak_alias(__libc_longjmp,siglongjmp)`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
