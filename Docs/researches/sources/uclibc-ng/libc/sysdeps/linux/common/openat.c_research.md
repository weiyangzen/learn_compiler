# Research: sources/uclibc-ng/libc/sysdeps/linux/common/openat.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/openat.c` provides the uClibc Linux implementation for `openat` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue, thread cancellation handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `_syscall4`.

Private syscall wrappers include `__syscall_openat`.

Symbol aliases include `strong_alias_untyped(__openat,openat)`.

Kernel syscall selectors referenced here include `__NR_openat`, `__NR___syscall_openat`.

## Control Flow

The wrapper checks the single-thread fast path first; multithreaded builds switch to asynchronous cancellation around the raw syscall and then restore the previous cancellation state.

Variadic mode arguments are read with `va_start`/`va_arg` before the syscall is issued, matching open-style ABI requirements.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `fcntl.h`, `stdarg.h`, `cancel.h`.

It depends on Linux syscall availability/signatures for `__NR_openat`, `__NR___syscall_openat`.

Threaded builds depend on uClibc cancellation helpers from `cancel.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `openat`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Cancellation-point behavior must match POSIX expectations while still preserving errno and raw syscall return values.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `openat` success and errno failure paths.

Threaded test signals should cover cancellation while blocked in the syscall and the single-thread fast path.
