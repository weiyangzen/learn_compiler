# Research: sources/valgrind/memcheck/tests/linux/timerfd-syscall.c

## Purpose
Exercises Valgrind interception of Linux `timerfd_create`, `timerfd_settime`, and `timerfd_gettime` through direct syscalls.

## Important APIs/data structures
Defines fallback syscall numbers for several architectures, wrappers for timerfd syscalls, `struct itimerspec`, `struct pollfd`, `tmr_type`, `TFD_TIMER_ABSTIME`, and helpers `getustime`, `set_timespec`, and `waittmr`.

## Control flow
For each configured clock, the program tests a relative one-shot timer, an absolute one-shot timer, a periodic timer observed after sleeps, and an `O_NONBLOCK` read that should fail with `EAGAIN` after ticks are flushed.

## Dependencies
Requires Linux timerfd syscalls, `poll`, `read`, `fcntl`, clock APIs, and architecture-specific syscall numbers when libc headers lack definitions.

## Integration points
Connects Valgrind syscall wrappers with timer fd creation, time structure reads/writes, polling, and fd flag manipulation.

## Risks
The test is timing-sensitive and allows ranges for periodic tick counts. Unsupported architectures hit preprocessor errors if syscall constants are absent.

## Test/build signals
Expected stderr describes each timer phase and reports success for the nonblocking empty read. Failures appear as `perror` messages, bad tick counts, or wrong `errno`.
