# Research: sources/musl/src/ctype/__ctype_get_mb_cur_max.c

## Purpose
Provides glibc-compatible ctype accessor state for classification tables, case-conversion tables, or multibyte-character width settings.

## Important APIs/Data Structures
The primary C symbols defined here are `__ctype_get_mb_cur_max`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 8 source lines, so its build footprint is small within this subset.

## Control Flow
Most paths are straight-line predicates or table lookups. Locale-suffixed wrappers ignore the locale argument and delegate to the core implementation, preserving musl's locale-insensitive C/POSIX classification behavior for these symbols.

## Dependencies
Direct includes: `stdlib.h`, `locale_impl.h`.

## Integration Points
Exports or defines `__ctype_get_mb_cur_max` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Table boundary checks and unsigned casts are important because ctype APIs accept `int` values outside plain `char` range. Wide-character range tables can silently misclassify Unicode code points if generated data or binary-search boundaries change.

## Test/Build Signals
Run narrow and wide ctype/towctrans/wcwidth conformance cases across ASCII boundaries, EOF-style negative inputs, and representative Unicode ranges.
