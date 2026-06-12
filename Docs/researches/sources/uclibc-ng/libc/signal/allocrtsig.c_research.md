# Research: sources/uclibc-ng/libc/signal/allocrtsig.c

## Purpose

`allocrtsig.c` exposes libc helpers that report the currently available realtime signal range, reserving signals for threading implementations where required.

## Important APIs and Data Structures

Important APIs are `__libc_current_sigrtmin` and `__libc_current_sigrtmax`. Important state is `current_rtmin` and `current_rtmax`, initialized from `__SIGRTMIN`/`__SIGRTMAX` or `-1` when realtime signal syscalls are unavailable.

## Control Flow

At compile time the file selects the reserved range based on `__NR_rt_sigaction`, `__UCLIBC_HAS_THREADS_NATIVE__`, and other thread options. At runtime the two functions simply return the current minimum or maximum value.

## Dependencies

Dependencies include `<signal.h>`, `<sys/syscall.h>`, kernel syscall availability, and uClibc threading configuration macros.

## Integration Points

It integrates signal-range queries with libc and thread libraries that need to avoid using internally reserved realtime signals.

## Risks

Risks include reserving too few or too many signals for a threading backend and returning usable-looking values on unsupported platforms. The disabled allocator code means the range is static after initialization.

## Test and Build Signals

Build signals are configurations with and without `__NR_rt_sigaction` and with different threading backends. Tests should compare returned ranges to `SIGRTMIN`/`SIGRTMAX` expectations and verify no thread-reserved signals are exposed.
