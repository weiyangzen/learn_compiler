# Research: sources/newlib-cygwin/newlib/libc/stdlib/wctob.c

## Purpose
Converts a wide character to a single-byte character when that conversion is exactly one byte.

## Important APIs/Data Structures
`wctob(wint_t wc)` uses local `mbstate_t`, `_REENT`, `_REENT_CHECK_MISC`, and `__WCTOMB`.

## Control Flow
It rejects `WEOF`, initializes a conversion state to zero, converts into an `MB_LEN_MAX` byte buffer, and returns the byte only if the converter reports length one.

## Dependencies
Includes reentrancy, wide character, stdio, string, limits, and stdlib local conversion declarations.

## Integration Points
Shares the same locale-selected backend as `wctomb`, making it sensitive to multibyte locale behavior.

## Risks
Characters valid only as multibyte sequences must return `EOF`; converter errors and non-initial states must not leak through the local state object.

## Test/Build Signals
Test `WEOF`, ASCII/single-byte success, multibyte-only characters, invalid wide characters, and locale changes.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/stdlib/wctob.c` from work item `group_006663`. The source has 25 line(s); extracted symbols: `wctob`.
