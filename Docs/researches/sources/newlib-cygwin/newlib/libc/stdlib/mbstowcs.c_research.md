# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbstowcs.c

## Purpose

`mbstowcs.c` implements the non-restartable public conversion from a multibyte string to a wide-character array.

## Important APIs/Data Structures

- `mbstowcs(wchar_t *pwcs, const char *s, size_t n)` converts at most `n` wide characters.

## Control Flow

The public function initializes or uses internal conversion state as required, then delegates to `_mbstowcs_r()` or equivalent backend logic to convert until NUL, output limit, or error.

## Dependencies

`newlib.h`, `stdlib.h`, and `wchar.h` provide configuration and declarations.

## Integration Points

`mbstowcs()` is the classic C API layered over the same locale-sensitive backend as restartable conversions, but with simpler state ownership.

## Risks

- The function assumes the source is NUL-terminated.
- Internal state makes behavior less explicit than `mbsrtowcs()` for stateful encodings.
- Destination size is expressed in wide characters, not bytes.

## Test/Build Signals

Tests should cover ASCII strings, multibyte locale strings, invalid sequences, output truncation, `pwcs == NULL` length queries if supported by the implementation, and NUL termination behavior.
