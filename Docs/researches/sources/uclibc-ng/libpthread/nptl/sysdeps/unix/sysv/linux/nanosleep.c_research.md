# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/nanosleep.c

## Purpose
- Cancellable `nanosleep` wrapper implemented through `clock_nanosleep`.

## Important APIs/Data Structures
- Defines `_NC(nanosleep)` and emits `CANCELLABLE_SYSCALL(int, nanosleep, ...)` with hidden libc linkage.

## Control Flow
- Calls `clock_nanosleep(CLOCK_REALTIME, 0, requested, remaining)`, translates nonzero return values into `errno` and `-1`, and lets the cancellation macro publish the public wrapper.

## Dependencies
- Depends on `<time.h>`, `<cancel.h>`, `clock_nanosleep`, and errno-setting support.

## Integration Points
- Provides the POSIX sleep cancellation point while sharing clock-nanosleep implementation details.

## Risks
- Signal interruption and remaining-time behavior must match POSIX `nanosleep`; using `CLOCK_REALTIME` must align with libc expectations.

## Test/Build Signals
- Signals include nanosleep interruption tests, cancellation tests, remaining-time validation, and builds with clock_nanosleep enabled.
