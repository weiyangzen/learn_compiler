# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__rt_sigwaitinfo.c

## Purpose
Implements `sigwaitinfo` as the no-timeout form of `sigtimedwait`.

## Important APIs/Data Structures
Exports `sigwaitinfo(const sigset_t *, siginfo_t *)` and marks cancellation handled through `LIBC_CANCEL_HANDLED()`.

## Control Flow
When an rt sigtimedwait syscall is available, the wrapper calls `sigtimedwait(set, info, NULL)` and relies on that implementation for cancellation and kernel interaction.

## Dependencies
Includes `<sys/syscall.h>`, `<stddef.h>`, `<signal.h>`, `and <cancel.h>` under the syscall availability guard.

## Integration Points
Provides the POSIX realtime signal wait API while sharing all syscall, time64, and cancellation behavior with `__rt_sigtimedwait.c`.

## Risks
If `sigtimedwait is not selected consistently in the build`, `sigwaitinfo` can be missing or inherit incorrect cancellation semantics.

## Test/Build Signals
Build under `UCLIBC_HAS_REALTIME`; runtime tests should block a signal, send it, and verify returned signal information matches `sigtimedwait` behavior.

