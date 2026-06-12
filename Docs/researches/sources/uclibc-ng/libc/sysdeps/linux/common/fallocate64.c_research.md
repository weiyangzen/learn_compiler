# Research: sources/uclibc-ng/libc/sysdeps/linux/common/fallocate64.c
## Purpose
Implements the uClibc Linux wrapper for large-file space allocation.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include fallocate.
Notable symbols/macros detected in this file:
- `__libc_fallocate64`
- `fallocate64`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `sys/syscall.h`
- `fcntl.h`
- `bits/kernel-features.h`
- `stdint.h`
- `errno.h`
- kernel syscall numbers: `__NR_fallocate`
- kernel feature probes from `bits/kernel-features.h`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(__libc_fallocate64,fallocate64)`.
- Kernel integration is through `__NR_fallocate`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.
- Stack/heap fallback sizing must stay bounded and freed on every error path.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
