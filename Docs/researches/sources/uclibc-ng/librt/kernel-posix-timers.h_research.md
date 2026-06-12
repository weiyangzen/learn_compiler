# Research: sources/uclibc-ng/librt/kernel-posix-timers.h

## Purpose

`kernel-posix-timers.h` defines internal `librt` timer state for Linux POSIX timers.

## Important APIs/Data Structures

Important declarations include `__no_posix_timers`, `__start_helper_thread`, `__helper_once`, `__helper_tid`, `__active_timer_sigev_thread`, `__active_timer_sigev_thread_lock`, `kernel_timer_t`, and `struct timer`.

## Control Flow

The header has no executable flow. It defines the user-level timer object that wraps a kernel timer ID and, when thread notifications are supported, stores callback function, signal value, attributes, and list linkage.

## Dependencies

It depends on feature headers, signal types, `setjmp.h`, `sys/types.h`, and optionally `pthread.h` for native-thread configurations.

## Integration Points

The timer implementation files cast `timer_t` to `struct timer *` and use the leading fields for all supported operations.

## Risks

The comment in `struct timer` is ABI-sensitive: fields used by `timer_create` allocation must remain at the start. SIGEV_THREAD declarations exist even though current create code rejects that mode.

## Test/Build Signals

Build signals are successful compilation under threaded and non-threaded configurations. Runtime signals include create/set/get/delete timer tests.
