# Research: sources/newlib-cygwin/newlib/libc/time/difftime.c

## Purpose
Computes the arithmetic difference between two `time_t` values as `double`.

## Important APIs/Data Structures
Exported/local functions or labels: `difference`. Key macros/constants: none detected. Data structures touched: `time_t`.

## Control Flow
The implementation enters through `difference`, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `time`, `times` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `<time.h>`, `<time.h>`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 37 lines in the listed source file.
