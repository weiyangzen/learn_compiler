# Research: sources/musl/src/time/strftime.c

## Purpose
This source file formats broken-down time according to `strftime` conversion rules.

## Important APIs/data structures
Functions defined here: `is_leap`, `week_num`, `__strftime_l`, `strftime`; weak/compat aliases: `__strftime_l -> strftime_l`; struct types referenced: `tm`; notable state fields touched include `h`, `tm_yday`, `tm_wday`, `tm_year`, `tm_mon`, `tm_mday`, `tm_hour`, `tm_min`, `__tm_gmtoff`, `tm_sec`.

## Control flow
loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `stdio.h`, `stdlib.h`, `string.h`, `langinfo.h`, `locale.h`, `ctype.h`, `time.h`, `limits.h`, `locale_impl.h`, `time_impl.h`; internal/public callees referenced: `__strftime_fmt_1`, `__tm_to_secs`, `__tm_to_tzname`, `__nl_langinfo_l`, `__strftime_l`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; shares process-wide timezone state with localtime, mktime, and formatting/parsing functions; weak aliases preserve ABI names and compatibility entry points.

## Risks
time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
