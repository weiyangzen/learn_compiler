# Research: sources/newlib-cygwin/newlib/libc/time/lcltime_r.c

## Purpose
Reentrant localtime conversion that applies timezone and DST rules.

## Important APIs/Data Structures
Exported/local functions or labels: `localtime_r`. Key macros/constants: none detected. Data structures touched: `named structs`, `struct tm`, `time_t`.

## Control Flow
The implementation enters through `localtime_r`, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `_tzset_unlocked`, `__tzcalc_limits`, `gmtime_r`, `localtime_r`, `time`, `TZ_LOCK`, `TZ_UNLOCK` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 126 lines in the listed source file.
