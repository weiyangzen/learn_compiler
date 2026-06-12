# Research: sources/uclibc-ng/librt/clock_nanosleep.c

## Purpose

`clock_nanosleep.c` implements POSIX clock-based sleeping with cancellation handling.

## Important APIs/Data Structures

The exported API is `clock_nanosleep(clockid_t, int, const struct timespec *, struct timespec *)`. It uses `MAKE_PROCESS_CPUCLOCK`, `SINGLE_THREAD_P`, `LIBC_CANCEL_ASYNC`, `LIBC_CANCEL_RESET`, and optional time64 structs.

## Control Flow

The function rejects `CLOCK_THREAD_CPUTIME_ID`, maps `CLOCK_PROCESS_CPUTIME_ID` to a process CPU clock, performs the syscall directly for single-threaded programs, and wraps the syscall in async cancellation state for threaded programs. It returns an error number rather than setting `errno` on syscall failure.

## Dependencies

Dependencies are Linux `clock_nanosleep` or `clock_nanosleep_time64` syscalls, `cancel.h`, `sys/syscall.h`, and CPU-clock encoding helpers.

## Integration Points

It integrates sleep cancellation semantics with the POSIX realtime clock API.

## Risks

The return convention differs from many libc calls. Threaded builds without `__NEW_THREADS` need scrutiny because the non-single-thread path is conditionally compiled.

## Test/Build Signals

Tests should verify relative and absolute sleeps, interruption remainder handling, cancellation, invalid CPU-thread clocks, and time64 conversions.
