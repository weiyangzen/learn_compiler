# Research: sources/newlib-cygwin/newlib/libc/time/gmtime.c

## Purpose
Converts `time_t` to UTC broken-down time using static storage.

## Important APIs/Data Structures
Exported/local functions or labels: `gmtime`. Key macros/constants: `_GMT_OFFSET`. Data structures touched: `named structs`, `struct tm`, `time_t`.

## Control Flow
The implementation enters through `gmtime`, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `gmtime_r`, `time` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `<time.h>`, `<stdlib.h>`, `<time.h>`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 65 lines in the listed source file.
