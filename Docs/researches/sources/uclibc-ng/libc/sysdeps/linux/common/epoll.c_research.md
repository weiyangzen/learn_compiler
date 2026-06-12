# Research: sources/uclibc-ng/libc/sysdeps/linux/common/epoll.c
## Purpose
Implements the uClibc Linux wrapper for epoll.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include epoll_create, epoll_create1, epoll_ctl, epoll_pwait, epoll_wait, syscall_epoll_pwait.
Notable symbols/macros detected in this file:
- `epoll_create`
- `epoll_create1`
- `epoll_ctl`
- `_syscall6`
- `__NC`
- `epoll_wait`
- `epoll_event`
- `__NR___syscall_epoll_pwait`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `sys/epoll.h`
- `cancel.h`
- `signal.h`
- `stddef.h`
- kernel syscall numbers: `__NR_epoll_create`, `__NR_epoll_create1`, `__NR_epoll_ctl`, `__NR_epoll_pwait`, `__NR_epoll_wait`, `__NR_syscall_epoll_pwait`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_epoll_create`, `__NR_epoll_create1`, `__NR_epoll_ctl`, `__NR_epoll_pwait`, `__NR_epoll_wait`, `__NR_syscall_epoll_pwait`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
