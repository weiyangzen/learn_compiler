# Research: sources/uclibc-ng/libc/sysdeps/linux/common/getcwd.c
## Purpose
Implements the uClibc Linux wrapper for current working directory query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include getcwd, syscall_getcwd.
Notable symbols/macros detected in this file:
- `__syscall_getcwd`
- `_syscall2`
- `__NR___syscall_getcwd`
- `getcwd`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `stdlib.h`
- `errno.h`
- `sys/stat.h`
- `dirent.h`
- `string.h`
- `unistd.h`
- `sys/param.h`
- `sys/syscall.h`
- kernel syscall numbers: `__NR_getcwd`, `__NR_syscall_getcwd`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(getcwd)`.
- Kernel integration is through `__NR_getcwd`, `__NR_syscall_getcwd`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
- Directory iteration tests should cover mixed entry names, small buffers, d_type propagation, and 32/64-bit conversion paths.
