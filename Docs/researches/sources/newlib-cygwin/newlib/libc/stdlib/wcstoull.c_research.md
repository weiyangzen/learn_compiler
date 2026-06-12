# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstoull.c

## Purpose
Converts wide strings to `unsigned long long` with public, locale-specific, and reentrant entry points.

## Important APIs/Data Structures
`_wcstoull_l`, `_wcstoull_r`, `wcstoull_l`, and `wcstoull` share the same parser; `ULLONG_MAX`, `_REENT_ERRNO`, and `locale_t` are the key data/API hooks.

## Control Flow
The parser skips locale-aware wide whitespace, consumes an optional sign, recognizes `0x` for hexadecimal, derives base 8/10/16 when base is zero, accumulates digits up to base 36, and uses cutoff/cutlim checks to detect overflow before updating `endptr`.

## Dependencies
Includes wide character, errno, reentrancy, limits, and locale headers; uses `iswspace_l` and `__get_current_locale`.

## Integration Points
Public functions are omitted under `_REENT_ONLY`; reentrant callers can pass explicit `_reent`, while normal callers use `_REENT` and the current locale.

## Risks
Base validation differs from conversion failure, negative input wraps as unsigned, and `endptr` must point to the original input when no digits are consumed.

## Test/Build Signals
Useful signals include bases 0/2/8/10/16/36, invalid bases, overflow to `ULLONG_MAX` with `ERANGE`, no-conversion cases, signs, whitespace, and locale-aware whitespace.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/stdlib/wcstoull.c` from work item `group_006663`. The source has 232 line(s); extracted symbols: `_wcstoull_l`, `_wcstoull_r`, `wcstoull_l`, `wcstoull`.
