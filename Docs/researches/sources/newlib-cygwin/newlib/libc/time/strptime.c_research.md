# Research: sources/newlib-cygwin/newlib/libc/time/strptime.c

## Purpose
Parses date/time text according to `strptime` format directives into a caller-provided `struct tm`.

## Important APIs/Data Structures
Exported/local functions or labels: `is_leap_year`, `match_string`, `first_day`, `set_week_number_sun`, `set_week_number_mon`, `set_week_number_mon4`, `strptime_l`, `strptime`. Key macros/constants: `_GNU_SOURCE`, `_ctloc`, `SET_MDAY`, `SET_MON`, `SET_YEAR`, `SET_WDAY`, `SET_YDAY`, `SET_YMD`. Data structures touched: `named structs`, `struct tm`, `time_t`.

## Control Flow
The parser consumes the input and format in tandem, matches literals/whitespace, dispatches conversion directives, parses numeric and named fields, handles composite directives recursively, and updates `tm` fields as information is discovered.

## Dependencies
headers `<stddef.h>`, `<stdio.h>`, `<time.h>`, `<string.h>`, `<strings.h>`, `<ctype.h>`, `<stdlib.h>`, `<errno.h>`, `<inttypes.h>`, `<limits.h>`, plus 1 more; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
Ambiguous or partial dates can leave fields inconsistent. Locale names, week numbers, leap seconds, and timezone tokens are common edge cases.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 518 lines in the listed source file.
