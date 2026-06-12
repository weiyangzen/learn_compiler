# Research: sources/newlib-cygwin/newlib/libc/time/tzset.c

## Purpose
Public timezone initialization wrapper around the reentrant/unlocked parser.

## Important APIs/Data Structures
Exported/local functions or labels: `_tzset_unlocked`, `tzset`, `where`. Key macros/constants: none detected. Data structures touched: `named structs`.

## Control Flow
The implementation enters through `_tzset_unlocked`, `tzset`, `where`, manipulates `time_t`/`struct tm` data, and coordinates with helper calls/macros `_tzset_unlocked`, `time`, `TZ_LOCK`, `TZ_UNLOCK` as needed for timezone, formatting, or clock conversion.

## Dependencies
headers `<time.h>`, `<_ansi.h>`, `<reent.h>`, `<time.h>`, `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Calendar code is sensitive to overflow, leap years, DST boundaries, locale data, and global timezone state. Reentrant variants reduce but do not remove shared-state risk.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 124 lines in the listed source file.
