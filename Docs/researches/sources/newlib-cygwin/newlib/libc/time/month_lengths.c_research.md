# Research: sources/newlib-cygwin/newlib/libc/time/month_lengths.c

## Purpose
Defines common-year and leap-year month length tables used by time conversion routines.

## Important APIs/Data Structures
Exported/local functions or labels: none detected. Key macros/constants: none detected. Data structures touched: none detected.

## Control Flow
The implementation enters through none detected, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `time` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 14 lines in the listed source file.
