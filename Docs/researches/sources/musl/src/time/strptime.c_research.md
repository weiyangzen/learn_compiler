# Research: sources/musl/src/time/strptime.c

## Purpose
This source file parses formatted date/time strings into `struct tm` fields.

## Important APIs/data structures
struct types referenced: `tm`; notable state fields touched include `h`, `tm_wday`, `tm_mon`, `tm_mday`, `tm_hour`, `tm_yday`, `tm_min`, `tm_sec`, `tm_year`, `__tm_gmtoff`.

## Control flow
loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `stdlib.h`, `langinfo.h`, `time.h`, `ctype.h`, `stddef.h`, `string.h`, `strings.h`, `time_impl.h`; internal/public callees referenced: `__tzname_to_isdst`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; shares process-wide timezone state with localtime, mktime, and formatting/parsing functions.

## Risks
the main risk is semantic drift from the POSIX/musl contract despite the small implementation.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
