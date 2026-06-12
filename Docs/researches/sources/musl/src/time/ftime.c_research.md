# Research: sources/musl/src/time/ftime.c

## Purpose
This source file implements musl time and calendar API behavior. In this file the primary exported implementation is `ftime`.

## Important APIs/data structures
Functions defined here: `ftime`; struct types referenced: `timeb`, `timespec`; notable state fields touched include `h`, `time`, `tv_sec`, `millitm`, `tv_nsec`, `timezone`, `dstflag`.

## Control flow
the file is mostly a straight-through wrapper: validate inputs, delegate to the internal helper or syscall, and return the musl/POSIX result.

## Dependencies
headers: `sys/timeb.h`, `time.h`; internal/public callees referenced: `clock_gettime`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; shares process-wide timezone state with localtime, mktime, and formatting/parsing functions.

## Risks
the main risk is semantic drift from the POSIX/musl contract despite the small implementation.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
