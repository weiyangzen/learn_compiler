# Research: sources/uclibc-ng/libc/sysdeps/linux/common/open.c
## Purpose
Implements the uClibc Linux wrapper for file open.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include open, open2_nocancel, openat, syscall_open.
Notable symbols/macros detected in this file:
- `__NC(open2)`
- `open`
- `__open2_nocancel`
- `__open_nocancel`
- `__NR___syscall_open`
- `__NR___open2_nocancel`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `fcntl.h`
- `stdarg.h`
- `cancel.h`
- kernel syscall numbers: `__NR_open`, `__NR_open2_nocancel`, `__NR_openat`, `__NR_syscall_open`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_open`, `__NR_open2_nocancel`, `__NR_openat`, `__NR_syscall_open`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
