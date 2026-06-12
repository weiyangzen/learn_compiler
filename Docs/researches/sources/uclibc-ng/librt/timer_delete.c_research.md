# Research: sources/uclibc-ng/librt/timer_delete.c

## Purpose

`timer_delete.c` implements POSIX `timer_delete` on top of Linux kernel timers.

## Important APIs/Data Structures

Important APIs/data structures are `timer_delete`, `timer_t`, `kernel_timer_t`, and `struct timer` from `kernel-posix-timers.h`.

## Control Flow

The function casts `timer_t` to `struct timer *`, calls `timer_delete` on `ktimerid`, frees the wrapper on success, and returns -1 on syscall failure. It is compiled only when the corresponding timer syscall macro is available.

## Dependencies

Dependencies include `<time.h>`, `<sys/syscall.h>`, errno/allocation headers as needed, `kernel-posix-timers.h`, and optional time64 helpers.

## Integration Points

These files share the invariant that public `timer_t` is a pointer to uClibc-ng's `struct timer` wrapper containing the kernel timer ID.

## Risks

Risks include invalid `timer_t` pointers, unsupported `SIGEV_THREAD`, partial allocation of `struct timer`, and time64 conversion mismatches.

## Test/Build Signals

Tests should create a timer, set/get it, read overruns, delete it, and cover invalid timer IDs plus time64-enabled builds.
