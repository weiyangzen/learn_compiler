# Research: sources/newlib-cygwin/newlib/libc/posix/sleep.c

## Purpose
Implements `sleep` in terms of `nanosleep` when the target supplies `HAVE_NANOSLEEP`.

## Important APIs/Data Structures
`sleep(unsigned seconds)` and `struct timespec`.

## Control Flow
Builds a seconds-only timespec, calls `nanosleep`, returns zero on full sleep, returns remaining seconds on `EINTR`, and returns unsigned `-1` for other errors.

## Dependencies
`errno.h`, `time.h`, `unistd.h`, `limits.h`, and target `nanosleep`.

## Integration Points
Supplies the POSIX sleep API for newlib configurations where it is not provided by the system layer.

## Risks
The remaining seconds are masked through `UINT_MAX`; non-`EINTR` errors return `(unsigned)-1`, matching historic newlib behavior but easy for callers to mishandle.

## Test/Build Signals
Compiled only with `HAVE_NANOSLEEP`. Tests should cover full completion, interrupted sleep with remaining time, and error propagation from target `nanosleep`.
