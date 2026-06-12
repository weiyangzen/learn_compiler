# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__rt_sigtimedwait.c

## Purpose
Implements the cancellable `sigtimedwait` wrapper over `rt_sigtimedwait` or `rt_sigtimedwait_time64`.

## Important APIs/Data Structures
Exports `sigtimedwait through CANCELLABLE_SYSCALL and defines the nocancel implementation __NC(sigtimedwait). It uses sigset_t`, `siginfo_t`, `struct timespec`, `SIGCANCEL`, `SIGSETXID`, `SI_TKILL`, `SI_USER`, `and __SYSCALL_SIGSET_T_SIZE`.

## Control Flow
The function optionally copies the input signal set, removes internal thread cancellation signals, selects the time64 syscall when enabled, invokes the kernel with the uClibc/kernel sigset size, then normalizes `SI_TKILL` to `SI_USER` for compatibility.

## Dependencies
Includes `<sys/syscall.h>`, `<signal.h>`, `<cancel.h>`, `native pthread internals when enabled`, `and internal/time64_helpers.h` for time64 conversion.

## Integration Points
Used by `sigwaitinfo` and realtime signal APIs; participates in libc cancellation handling and native-thread signal discipline.

## Risks
Incorrect filtering of `SIGCANCEL`/`SIGSETXID`, wrong sigset size, or time64 selection errors can expose internal signals, block cancellation, or break 32-bit time-safe builds.

## Test/Build Signals
Build with realtime, native threads, and time64 combinations; runtime tests should verify timeout behavior, cancellation behavior, and `raise()`/`sigwaitinfo` si_code normalization.

