# Research: sources/newlib-cygwin/newlib/libc/string/str-two-way.h

## Purpose
Template header implementing linear-time byte substring search using the Two-Way algorithm with an optional bad-byte table for long needles.

## Important APIs/Data Structures
Requires includers to define `RETURN_TYPE` and `AVAILABLE`; optionally accepts `CMP_FUNC` and `CANON_ELEMENT`; provides `critical_factorization`, `two_way_short_needle`, and `two_way_long_needle` before undefining template macros.

## Control Flow
It computes a critical factorization of the needle, searches the right half before the left, tracks periodic memory for repeated needles, and for long needles builds a shift table indexed by canonicalized byte values.

## Dependencies
Includes `<limits.h>`, `<stdint.h>`, and `<_ansi.h>`; depends on includer-provided string length availability semantics and comparison/canonicalization functions.

## Integration Points
Instantiated by substring search implementations such as `strstr`, `strcasestr`, and `memmem` to share the core algorithm while adapting return type and bounded/NUL-terminated availability.

## Risks
Template macro contracts are strict: wrong `AVAILABLE` updates or signed/canonical byte handling can cause out-of-bounds reads or missed matches.

## Test/Build Signals
Best signals are substring tests covering empty needles in callers, periodic needles, long needles over `LONG_NEEDLE_THRESHOLD`, case-insensitive canonicalization, and bounded haystacks.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/str-two-way.h` from work item `group_006663`. The source has 416 line(s); extracted symbols: `critical_factorization`.
