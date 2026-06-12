# Research: sources/newlib-cygwin/newlib/libc/stdlib/mblen.c

## Purpose

`mblen.c` implements the public `mblen()` wrapper for determining the length of the next multibyte character.

## Important APIs/Data Structures

- `mblen(const char *s, size_t n)` returns the byte length, zero for NUL, `-1` for invalid, or reset status for `s == NULL`.

## Control Flow

The public function uses static/internal conversion state where required, handles `s == NULL` as a state reset/query, and delegates actual decoding to `_mblen_r()` or `__MBTOWC` depending on configuration.

## Dependencies

`newlib.h`, `stdlib.h`, `wchar.h`, and `local.h` supply configuration, declarations, `mbstate_t`, and conversion hooks.

## Integration Points

`mblen()` is a stateful C library API layered over the same backend as `mbtowc` and `mbrtowc`. It shares locale and reentrancy state with other multibyte conversion wrappers.

## Risks

- Static conversion state makes the public API unsuitable for unsynchronized concurrent use.
- Return values for incomplete and invalid sequences must match the C contract even though backend helpers use internal codes.

## Test/Build Signals

Tests should cover ASCII, NUL, invalid bytes, incomplete multibyte sequences, `s == NULL`, stateful encodings, and `_MB_CAPABLE` disabled builds.
