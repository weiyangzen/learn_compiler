# Research: sources/musl/src/time/localtime_r.c

## Purpose
This source file implements musl time and calendar API behavior.

## Important APIs/data structures
weak/compat aliases: `__localtime_r -> localtime_r`; struct types referenced: `tm`; notable state fields touched include `h`, `tm_isdst`, `__tm_gmtoff`, `__tm_zone`.

## Control flow
the file is mostly a straight-through wrapper: validate inputs, delegate to the internal helper or syscall, and return the musl/POSIX result.

## Dependencies
headers: `time_impl.h`, `errno.h`, `limits.h`; internal/public callees referenced: `__localtime_r`, `__secs_to_zone`, `__secs_to_tm`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; weak aliases preserve ABI names and compatibility entry points.

## Risks
time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
