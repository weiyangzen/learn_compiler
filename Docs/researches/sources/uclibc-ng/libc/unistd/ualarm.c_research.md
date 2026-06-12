# Research: sources/uclibc-ng/libc/unistd/ualarm.c

## Purpose

`ualarm.c` implements `ualarm()`, the BSD/XSI microsecond alarm API, for uClibc-ng. It schedules delivery of `SIGALRM` through the process real-time interval timer and returns the previous timer's remaining time in microseconds.

## Important APIs and Data Structures

- `useconds_t ualarm(useconds_t value, useconds_t interval)` is the exported function.
- `struct itimerval itimer` is initialized with `it_interval` from `interval` and `it_value` from `value`.
- `struct itimerval otimer` receives the previous timer state from `setitimer()`.
- `setitimer(ITIMER_REAL, &itimer, &otimer)` is the underlying system interface.

## Control Flow

The function builds a constant `itimerval` with zero seconds and raw microsecond fields for both the initial expiration and repeating interval. It calls `setitimer()` for `ITIMER_REAL`. On failure, it returns `(useconds_t)-1`; on success, it converts the previous `it_value` seconds and microseconds back to a single microsecond count and returns that value.

## Dependencies

The file depends on `<sys/time.h> for struct itimerval`, `ITIMER_REAL`, `and setitimer()`, `<sys/types.h> and <unistd.h> for useconds_t`, `and <time.h>` through local convention. It relies on the kernel's interval-timer implementation and process signal handling for actual alarm delivery.

## Integration Points

`ualarm()` shares the process `ITIMER_REAL` timer with `alarm()` and any direct `setitimer(ITIMER_REAL, ...)` callers. It is part of libc's unistd surface and integrates with applications expecting microsecond-resolution alarm scheduling. Because it uses the real-time interval timer, expiration is tied to wall-clock elapsed time and sends the same signal path as classic alarms.

## Risks

The initializer assigns `useconds_t` values directly to `tv_usec` without normalizing values at or above one million microseconds, so behavior depends on what `setitimer()` accepts for non-normalized `timeval` fields. The return expression can overflow `useconds_t` if the previous remaining timer is very large. Returning `-1` through an unsigned `useconds_t` type follows the historical API but can be awkward for callers that do not check `errno`.

## Test and Build Signals

Build validation is straightforward: this file should compile wherever `setitimer()` and `useconds_t` are available. Runtime tests should verify one-shot scheduling, repeating interval scheduling, cancellation with zero values, preservation and return of the previous timer, and failure behavior for invalid `timeval` inputs if the platform rejects large microsecond fields. Integration tests should check interaction with `alarm()` or direct `setitimer()` calls because they operate on the same underlying timer.
