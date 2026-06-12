# Research: sources/newlib-cygwin/newlib/libc/include/sys/timespec.h

## Purpose
This header provides POSIX timer interval structures and BSD timeval/timespec conversion macros. It is the public companion to the lower-level `sys/_timespec.h`.

## Important APIs/Data Structures
It exposes `TIMEVAL_TO_TIMESPEC` and `TIMESPEC_TO_TIMEVAL` under BSD visibility and defines `struct itimerspec` with `it_interval` and `it_value` as `struct timespec`.

## Control Flow
The conversion macros perform simple field assignment and microsecond/nanosecond scaling. Preprocessor control exposes the conversion macros only when `__BSD_VISIBLE` is true.

## Dependencies
It includes `sys/cdefs.h` and `sys/_timespec.h`. The conversion macros also assume `struct timeval` is visible in the including context.

## Integration Points
POSIX timer APIs use `struct itimerspec`. BSD-compatible code uses the conversion macros when bridging `gettimeofday`/`select` style timevals with nanoscale timespec APIs.

## Risks
The conversion macros truncate nanoseconds to microseconds when converting to timeval. They do not validate `tv_nsec` range. Use without `struct timeval` in scope can fail depending on include order.

## Test/Build Signals
Compile tests should include this header alone and through `sys/time.h`. Unit tests should verify conversion scaling and `struct itimerspec` layout.
