# Research: sources/newlib-cygwin/newlib/libc/time/tzcalc_limits.c

## Purpose
Computes concrete DST transition instants for a requested year from the rules parsed by `tzset_r`.

## Important APIs/Data Structures
Exported/local functions or labels: `__tzcalc_limits`. Key macros/constants: none detected. Data structures touched: `time_t`.

## Control Flow
It converts `J`, day-of-year, and `M.m.w.d` rules into day counts, applies leap-year adjustments and transition times, stores changes in `__tzinfo_type`, and records the computed year.

## Dependencies
headers `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Leap-day and southern-hemisphere season ordering are easy failure points. Consumers depend on the cached year staying synchronized with the active TZ rule set.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 76 lines in the listed source file.
