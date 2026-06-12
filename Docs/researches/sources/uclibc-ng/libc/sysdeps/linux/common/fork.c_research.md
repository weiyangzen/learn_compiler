# Research: sources/uclibc-ng/libc/sysdeps/linux/common/fork.c
## Purpose
Implements the uClibc Linux wrapper for process fork.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include clone, fork, libc_fork.
Notable symbols/macros detected in this file:
- `fork`
- `__NR___libc_fork`
- `__libc_fork`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- `cancel.h`
- `sys/types.h`
- `signal.h`
- `stddef.h`
- kernel syscall numbers: `__NR_clone`, `__NR_fork`, `__NR_libc_fork`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(fork,__libc_fork)`, `libc_hidden_def(fork)`, `libc_hidden_weak(fork)`.
- Kernel integration is through `__NR_clone`, `__NR_fork`, `__NR_libc_fork`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
