# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbrlen.c

## Purpose

`mbrlen.c` implements `mbrlen()` by adapting the restartable multibyte-to-wide conversion routine.

## Important APIs/Data Structures

- `mbrlen(const char *s, size_t n, mbstate_t *ps)` returns the length of the next multibyte character.

## Control Flow

The function calls `mbrtowc(NULL, s, n, ps)` so no wide character is stored; all decoding, state handling, and error mapping are delegated.

## Dependencies

`reent.h`, `newlib.h`, `wchar.h`, `stdlib.h`, `stdio.h`, and `errno.h` provide declarations and error state.

## Integration Points

`mbrlen()` is the lightweight public companion to `mbrtowc()`, sharing exactly the same conversion state semantics.

## Risks

- Any bug in `mbrtowc()` propagates directly to `mbrlen()`.
- The caller must manage `mbstate_t` correctly for stateful encodings.

## Test/Build Signals

Tests can mirror `mbrtowc()` cases while asserting that no destination write is needed: ASCII, NUL, incomplete, invalid, `s == NULL`, and stateful sequence continuation.
