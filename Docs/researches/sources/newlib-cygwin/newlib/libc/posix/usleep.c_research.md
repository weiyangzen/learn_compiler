# Research: sources/newlib-cygwin/newlib/libc/posix/usleep.c

## Purpose
Implements `usleep` through `nanosleep` for targets with nanosleep support.

## Important APIs/Data Structures
`usleep(useconds_t)`, `struct timespec`, and microsecond-to-second/nanosecond conversion.

## Control Flow
Splits the input into seconds and residual microseconds, converts the residual to nanoseconds, calls `nanosleep`, and returns `0` or `-1`.

## Dependencies
`errno.h`, `time.h`, `unistd.h`, and target `nanosleep`.

## Integration Points
Provides the legacy microsecond sleep API on configurations that expose `HAVE_NANOSLEEP`.

## Risks
There is no explicit range validation; behavior for values beyond target-supported timespec ranges depends on type widths and `nanosleep`.

## Test/Build Signals
Compiled only with `HAVE_NANOSLEEP`. Tests should validate conversion boundaries around 999999/1000000 microseconds and interrupted/error returns.
