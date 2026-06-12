# Research: sources/newlib-cygwin/newlib/libc/time/gmtime_r.c

## Purpose
Reentrant UTC conversion from `time_t` into caller-provided `struct tm`.

## Important APIs/Data Structures
Exported/local functions or labels: `gmtime_r`. Key macros/constants: `EPOCH_ADJUSTMENT_DAYS`, `ADJUSTED_EPOCH_YEAR`, `ADJUSTED_EPOCH_WDAY`, `DAYS_PER_ERA`, `DAYS_PER_CENTURY`, `DAYS_PER_4_YEARS`, `DAYS_PER_YEAR`, `DAYS_IN_JANUARY`, `DAYS_IN_FEBRUARY`, `YEARS_PER_ERA`. Data structures touched: `named structs`, `struct tm`, `time_t`.

## Control Flow
The implementation enters through `gmtime_r`, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `__tzcalc_limits`, `gmtime_r`, `time` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 100 lines in the listed source file.
