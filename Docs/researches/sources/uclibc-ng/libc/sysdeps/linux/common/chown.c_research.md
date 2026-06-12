# Research: sources/uclibc-ng/libc/sysdeps/linux/common/chown.c
## Purpose
Implements the uClibc Linux wrapper for file ownership change.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include chown, chown32, fchownat, syscall_chown.
Notable symbols/macros detected in this file:
- `chown`
- `_syscall3`
- `__NR_chown`
- `__NR___syscall_chown`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- `bits/wordsize.h`
- `fcntl.h`
- kernel syscall numbers: `__NR_chown`, `__NR_chown32`, `__NR_fchownat`, `__NR_syscall_chown`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(chown)`.
- Kernel integration is through `__NR_chown`, `__NR_chown32`, `__NR_fchownat`, `__NR_syscall_chown`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
