# Research: sources/valgrind/include/vki/vki-scnums-32bit-linux.h

## Purpose

`vki-scnums-32bit-linux.h` provides shared Linux syscall numbers for newer 32-bit time64 interfaces in Valgrind's VKI layer. It supplements architecture syscall tables with generic `__BITS_PER_LONG == 32` asm-generic numbers for 64-bit time syscalls and `futex_waitv`.

## Important APIs and Data Structures

- Time64 syscall macros include `__NR_clock_gettime64`, `__NR_clock_settime64`, `__NR_clock_adjtime64`, `__NR_clock_getres_time64`, and `__NR_clock_nanosleep_time64`.
- Timer and timerfd macros include `__NR_timer_gettime64`, `__NR_timer_settime64`, `__NR_timerfd_gettime64`, and `__NR_timerfd_settime64`.
- Polling, message, and IPC timeout macros include `__NR_pselect6_time64`, `__NR_ppoll_time64`, `__NR_io_pgetevents_time64`, `__NR_recvmmsg_time64`, `__NR_mq_timedsend_time64`, `__NR_mq_timedreceive_time64`, `__NR_semtimedop_time64`, and `__NR_rt_sigtimedwait_time64`.
- Futex-related macros include `__NR_futex_time64` and `__NR_futex_waitv`.
- The file has no data structures; it is a numeric macro table.

## Control Flow

The header is guarded by `__VKI_SCNUMS_32BIT_LINUX_H` and contains only `#define` constants. There is no runtime control flow.

## Dependencies

The values are derived from Linux 5.2 asm-generic unistd sections for 32-bit long targets. The header is intended to be included by architecture-specific 32-bit syscall tables or syscall wrappers that need the shared time64 additions.

## Integration Points

Valgrind syscall dispatchers use these `__NR_*` values to recognize and route time64 syscalls on 32-bit Linux targets. The definitions integrate with syscall wrapper tables for clocks, timers, poll/select, message queues, semaphores, signal timed waits, and futex operations.

## Risks

The numeric range overlaps with newer syscall additions, so stale or duplicated values can misroute wrappers. This header is generic for 32-bit long targets, but architecture-specific syscall tables may still differ; consumers must include it only where the asm-generic numbers are correct.

## Test and Build Signals

Build signals include successful 32-bit target compilation without duplicate `__NR_*` conflicts. Runtime signals include syscall dispatch tests for time64 clock/timer calls, `ppoll_time64`, `pselect6_time64`, `futex_time64`, and `futex_waitv` using the expected wrapper numbers.
