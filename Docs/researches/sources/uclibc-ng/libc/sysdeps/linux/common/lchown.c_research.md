# Research: sources/uclibc-ng/libc/sysdeps/linux/common/lchown.c
## Purpose
Implements the uClibc Linux wrapper for symlink-aware ownership change.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include fchownat, lchown, lchown32, syscall_lchown.
Notable symbols/macros detected in this file:
- `lchown`
- `_syscall3`
- `__NR_lchown`
- `__NR___syscall_lchown`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- `bits/wordsize.h`
- `fcntl.h`
- kernel syscall numbers: `__NR_fchownat`, `__NR_lchown`, `__NR_lchown32`, `__NR_syscall_lchown`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_fchownat`, `__NR_lchown`, `__NR_lchown32`, `__NR_syscall_lchown`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
