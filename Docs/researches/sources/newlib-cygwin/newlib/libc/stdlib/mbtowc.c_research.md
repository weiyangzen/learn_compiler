# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbtowc.c

## Purpose

`mbtowc.c` implements the public non-restartable conversion of one multibyte character to `wchar_t`.

## Important APIs/Data Structures

- `mbtowc(wchar_t *pwc, const char *s, size_t n)` returns the number of bytes consumed, zero for NUL, or `-1` for invalid input.

## Control Flow

The function handles `s == NULL` as a state reset/query and otherwise delegates to `_mbtowc_r()` or `__MBTOWC` with the current reentrancy state.

## Dependencies

`newlib.h`, `stdlib.h`, `wchar.h`, and `local.h` supply configuration, declarations, and the conversion backend.

## Integration Points

This is the classic single-character conversion API. It shares decoding with `mblen`, `mbrtowc`, and string conversion routines but hides the state object from callers.

## Risks

- Implicit state can be problematic in threaded or interleaved stateful conversions.
- The destination pointer may be `NULL`, so backend calls must tolerate a dummy storage path.
- Incomplete sequences are mapped to the classic API's error-style contract rather than restartable semantics.

## Test/Build Signals

Tests should cover ASCII, NUL, null destination, `s == NULL`, invalid and incomplete sequences, stateful locale transitions, and `_REENT_ONLY`/size-optimized variants.
