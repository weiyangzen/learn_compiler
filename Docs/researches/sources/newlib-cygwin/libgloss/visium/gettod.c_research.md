# Research: sources/newlib-cygwin/libgloss/visium/gettod.c

## Purpose

`gettod.c` provides serial-library stubs for time queries on Visium when no host time service is present.

## Important APIs/Data Structures

- Entry points: `gettimeofday(struct timeval *, void *)` and `clock(void)`.
- Both set `errno = ENOSYS` and return failure values.

## Control Flow

Each function reports unsupported functionality immediately and performs no hardware or host access.

## Dependencies

It depends on `<sys/time.h>`, `<time.h>`, and `<errno.h>`.

## Integration Points

`libserial.a` includes this file so time-related newlib references resolve in serial-only builds.

## Risks

Programs that require time must link a hosted backend instead. `clock()` always returns `(clock_t)-1`.

## Test/Build Signals

Runtime tests should assert `ENOSYS` for both APIs under the serial library.
