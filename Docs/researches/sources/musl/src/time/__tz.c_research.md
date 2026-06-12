# Research: sources/musl/src/time/__tz.c

## Purpose
This source file loads, parses, and applies timezone state for local time conversion.

## Important APIs/data structures
Functions defined here: `getint`, `getoff`, `getrule`, `getname`, `zi_read32`, `zi_dotprod`, `do_tzset`, `scan_trans`, `days_in_month`, `rule_to_secs`, `__secs_to_zone`, `__tzset`; weak/compat aliases: `__timezone -> timezone`, `__daylight -> daylight`, `__tzname -> tzname`, `__tzset -> tzset`; local macros/constants: `malloc`, `calloc`, `realloc`, `free`, `VEC`; struct types referenced: `tm`; notable state fields touched include `h`, `secure`, `__tm_zone`.

## Control flow
lock-free sections rely on atomic operations and retry loops around shared integer state; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `time_impl.h`, `stdint.h`, `limits.h`, `stdlib.h`, `string.h`, `sys/mman.h`, `ctype.h`, `libc.h`, `lock.h`, `fork_impl.h`; internal/public callees referenced: `__munmap`, `__map_file`, `__year_to_secs`, `__month_to_secs`, `__secs_to_zone`, `__tzset`, `__tm_to_tzname`, `__tzname_to_isdst`; global musl libc state.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; shares process-wide timezone state with localtime, mktime, and formatting/parsing functions; weak aliases preserve ABI names and compatibility entry points.

## Risks
time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; allocation and mapping failures must leave caller-visible state consistent.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
