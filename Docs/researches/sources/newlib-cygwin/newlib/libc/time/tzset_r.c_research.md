# Research: sources/newlib-cygwin/newlib/libc/time/tzset_r.c

## Purpose
Parses the `TZ` environment variable into newlib global timezone names, offsets, daylight flags, and transition rules in a reentrant-aware entry point.

## Important APIs/Data Structures
Exported/local functions or labels: `_tzset_unlocked_r`, `_tzset_r`. Key macros/constants: `sscanf`, `TZNAME_MIN`, `TZNAME_MAX`. Data structures touched: `named structs`, `time_t`.

## Control Flow
It reads `TZ`, caches the previous value, initializes defaults, parses standard/DST abbreviations and offsets, parses optional POSIX transition rules, fills `__tzinfo_type`, and sets `_timezone`, `_daylight`, and `_tzname`.

## Dependencies
headers `<_ansi.h>`, `<reent.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/types.h>`, `<sys/time.h>`, `"local.h"`; newlib `struct _reent`, timezone globals, and C library time headers.

## Integration Points
Integrated into portable libc time APIs used by application code and by other libc facilities that need calendar or timezone conversion.

## Risks
The parser is deliberately permissive but returns early on malformed input, leaving defaults. The cached environment copy and global timezone variables require locking by callers.

## Test/Build Signals
Test signal: libc time tests around epoch boundaries, leap years, DST transitions, timezone environment changes, formatting/parsing directives, and reentrant/static-buffer variants. Source footprint: 260 lines in the listed source file.
