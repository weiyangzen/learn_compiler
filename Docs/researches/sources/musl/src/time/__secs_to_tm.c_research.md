# Research: sources/musl/src/time/__secs_to_tm.c

## Purpose
This source file converts seconds since the Unix epoch into broken-down calendar fields.

## Important APIs/data structures
Functions defined here: `__secs_to_tm`; local macros/constants: `LEAPOCH`, `DAYS_PER_400Y`, `DAYS_PER_100Y`, `DAYS_PER_4Y`; struct types referenced: `tm`; notable state fields touched include `h`, `tm_year`, `tm_mon`, `tm_mday`, `tm_wday`, `tm_yday`, `tm_hour`, `tm_min`, `tm_sec`.

## Control flow
loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `time_impl.h`, `limits.h`; internal/public callees referenced: `__secs_to_tm`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals.

## Risks
time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
