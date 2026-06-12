# Research: sources/valgrind/memcheck/tests/post-syscall.c

## Purpose

`post-syscall.c` verifies that a syscall post-handler still runs when the syscall completes by being interrupted. It uses `nanosleep`, whose remaining-time output should be marked defined even when the call returns `EINTR`.

## Important APIs and Data Structures

The program uses `struct timespec req` and `rem`, a no-op signal `handler`, `signal`, `alarm`, `nanosleep`, `errno`, and `VALGRIND_CHECK_VALUE_IS_DEFINED`.

## Control Flow

`main` sets a two-second sleep, installs a `SIGALRM` handler, schedules an alarm for one second, and calls `nanosleep`. If the return is not `-1` with `errno == EINTR`, it prints failure. Otherwise it asks Memcheck to check that `rem` is defined and prints `PASSED`.

## Dependencies

It depends on `time.h`, `unistd.h`, `stdio.h`, `errno.h`, `signal.h`, and `../memcheck.h`. Correct behavior requires a POSIX signal/timer environment.

## Integration Points

The test integrates with Memcheck syscall wrappers, specifically the POST handling that marks kernel-written output buffers as defined after interrupted syscalls.

## Risks

Timing-sensitive tests can be affected by signal delivery or unusual `nanosleep` implementations. If the handler or alarm is changed, the test may stop reaching the interrupted path.

## Test and Build Signals

Expected output is `PASSED` with no `VALGRIND_CHECK_VALUE_IS_DEFINED` complaint for `rem`. A regression reports undefined bytes in `rem` or prints the failure message.
