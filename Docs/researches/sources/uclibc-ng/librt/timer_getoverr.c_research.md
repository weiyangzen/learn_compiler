# Research: sources/uclibc-ng/librt/timer_getoverr.c

## Purpose

`timer_getoverr.c` implements POSIX `timer_getoverrun` on top of Linux kernel timers.

## Important APIs/Data Structures

Important APIs/data structures are `timer_getoverrun`, `timer_t`, `kernel_timer_t`, and `struct timer` from `kernel-posix-timers.h`.

## Control Flow

The function casts `timer_t` to `struct timer *` and returns the kernel `timer_getoverrun` syscall result for `ktimerid`. It is compiled only when the corresponding timer syscall macro is available.

## Dependencies

Dependencies include `<time.h>`, `<sys/syscall.h>`, errno/allocation headers as needed, `kernel-posix-timers.h`, and optional time64 helpers.

## Integration Points

These files share the invariant that public `timer_t` is a pointer to uClibc-ng's `struct timer` wrapper containing the kernel timer ID.

## Risks

Risks include invalid `timer_t` pointers, unsupported `SIGEV_THREAD`, partial allocation of `struct timer`, and time64 conversion mismatches.

## Test/Build Signals

Tests should create a timer, set/get it, read overruns, delete it, and cover invalid timer IDs plus time64-enabled builds.
