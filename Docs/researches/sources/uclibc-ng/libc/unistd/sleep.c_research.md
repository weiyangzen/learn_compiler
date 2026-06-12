# Research: sources/uclibc-ng/libc/unistd/sleep.c

## Purpose

Implements POSIX `sleep`, preferring `nanosleep` when realtime support exists and falling back to signal/alarm logic otherwise.

## Important APIs/Data Structures

Uses `struct timespec`, `nanosleep`, `sigaction`, `sigprocmask`, `sigsuspend`, `alarm`, and a hidden/public `sleep` alias depending on configuration.

## Control Flow

With realtime support it calls `nanosleep` and returns remaining seconds on interruption. The fallback installs/coordinates signal handling around `SIGALRM`, uses `alarm`, suspends until wakeup, restores old state, and returns unslept time.

## Dependencies

Depends on `<errno.h>`, `<time.h>`, `<signal.h>`, `<unistd.h>`, and feature macro `__UCLIBC_HAS_REALTIME__`.

## Integration Points

Integrated with common POSIX timing APIs and thread/cancellation behavior indirectly through signal handling.

## Risks

Signal interactions are subtle, especially existing alarms, ignored/handled signals, and preserving errno/state across interruptions.

## Test/Build Signals

Signals are tests for full sleep, interrupted sleep, preexisting alarms, ignored SIGCHLD notes, and builds with/without realtime support.
