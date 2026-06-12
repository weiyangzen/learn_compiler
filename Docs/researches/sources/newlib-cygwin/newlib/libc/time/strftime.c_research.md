# Research: sources/newlib-cygwin/newlib/libc/time/strftime.c

## Purpose
Formats `struct tm` values into locale-aware calendar/time strings for narrow-character output.

## Important APIs/Data Structures
Exported/local functions or labels: `BUGS`, `iso_year_adjust`, `free_era_info`, `free_alt_digits`, `conv_to_alt_digits`, `CQ`, `strftime`, `strftime_l`, `_getenv_r`, `main`, `Example`, `recurse`. Key macros/constants: `CHAR`, `CQ`, `SFLG`, `_ctloc`, `snprintf`, `TOLOWER`, `STRTOUL`, `STRCPY`, `STRCHR`, `STRLEN`, plus 65 more. Data structures touched: `named structs`, `struct tm`, `time_t`.

## Control Flow
The formatter walks the format string, copies ordinary characters, dispatches `%` conversions to helpers, expands composite formats recursively, uses locale/timezone data, and tracks remaining buffer capacity.

## Dependencies
headers `<time.h>`, `<newlib.h>`, `<sys/config.h>`, `<stddef.h>`, `<stdio.h>`, `<time.h>`, `<string.h>`, `<stdlib.h>`, `<limits.h>`, `<ctype.h>`, plus 3 more; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
The large switch surface is sensitive to buffer accounting, locale-specific alternative forms, ISO week-year corner cases, and recursive expansion termination.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 1974 lines in the listed source file.
