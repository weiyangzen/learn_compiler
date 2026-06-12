# Research: sources/newlib-cygwin/winsup/cygwin/tzcode/tzfile.h

## Purpose
This header defines the TZif timezone file format constants and calendar constants used by the tzcode implementation. It documents the binary file layout read by `localtime.c`.

## Important APIs/data structures
- Path/default macros: `TZDIR` (`/usr/share/zoneinfo`), `TZDEFAULT` (`/etc/localtime`), and `TZDEFRULES` (`posixrules`).
- Format macro: `TZ_MAGIC` (`TZif`).
- `struct tzhead` models the fixed TZif header fields: magic, version, reserved bytes, and six big-endian count fields.
- Limit macros include `TZ_MAX_TIMES`, `TZ_MAX_TYPES`, `TZ_MAX_CHARS`, and `TZ_MAX_LEAPS`.
- Calendar constants include seconds/minutes/hours/day counts, month/day indexes, `TM_YEAR_BASE`, `EPOCH_YEAR`, `EPOCH_WDAY`, and leap-year helpers `isleap` and `isleap_sum`.

## Control flow
- No runtime control flow. The header supplies compile-time structure and constants for code that parses TZif files and performs calendar arithmetic.

## Dependencies
- Relies on `int_fast32_t` for `SECSPERDAY`; including code must define it before use, typically through `private.h` or `<stdint.h>`.
- The comments reference RFC 8536 semantics for TZif v1/v2/v3 files.

## Integration points
- `localtime.c` uses `struct tzhead` and the count/limit macros to validate and decode zone files.
- `localtime_wrapper.c` includes this header before the patched localtime body to catch integration issues early.
- The embedded `tz_posixrules.h` byte array follows this format.

## Risks
- Changing limits changes which zone files `tzset` accepts; raising limits affects stack/static memory use in `struct state`.
- The header duplicates several calendar macros from `private.h`; definitions must stay consistent.
- `struct tzhead` intentionally stores numeric fields as byte arrays, so parser code must continue using explicit big-endian decoders rather than direct integer reads.

## Test/build signals
- Build should ensure `tzfile.h` can be included after `private.h` without macro conflicts.
- Tests should load TZif files with v1/v2/v3 headers, boundary counts at the configured maxima, invalid count combinations, and default path/rule fallback behavior.
