# Research: sources/newlib-cygwin/newlib/libc/stdlib/mblen_r.c

## Purpose

`mblen_r.c` implements the reentrant form of `mblen()` using caller/current reentrancy state.

## Important APIs/Data Structures

- `_mblen_r(struct _reent *r, const char *s, size_t n, mbstate_t *state)` returns the byte length of the next multibyte character.

## Control Flow

The function handles reset/query input, chooses or initializes conversion state, calls the active `__MBTOWC` backend without storing a wide character, and maps backend errors to the public `mblen` result contract.

## Dependencies

`newlib.h`, `stdlib.h`, `wchar.h`, and `local.h` provide configuration and conversion hooks.

## Integration Points

The public `mblen()` wrapper delegates here in size-oriented or reentrant configurations. It also shares backend behavior with `_mbtowc_r` and `_mbrtowc_r`.

## Risks

- Caller-supplied state must be maintained across calls for stateful encodings.
- Invalid sequences must reset or preserve state according to the surrounding conversion contract.

## Test/Build Signals

Tests should use separate reentrancy/state objects to confirm isolation, and should cover valid, invalid, incomplete, NUL, and reset cases.
