# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbstowcs_r.c

## Purpose

`mbstowcs_r.c` implements the reentrant worker for classic multibyte-string to wide-string conversion.

## Important APIs/Data Structures

- `_mbstowcs_r(struct _reent *r, wchar_t *pwcs, const char *s, size_t n, mbstate_t *state)` performs the conversion with explicit reentrancy/state.

## Control Flow

The worker repeatedly converts the next multibyte character through the active backend, writes wide characters until the output limit or NUL terminator, and reports `(size_t)-1` on invalid input.

## Dependencies

`stdlib.h`, `wchar.h`, and `local.h` provide declarations and the selected `__MBTOWC` backend.

## Integration Points

The public `mbstowcs()` wrapper and code needing explicit reentrancy use this function. It shares locale decoding with `_mbtowc_r` and restartable string conversion routines.

## Risks

- Caller-provided state must be initialized correctly.
- Source strings must be NUL-terminated because this classic API has no byte bound.
- Error handling must keep `errno` and conversion state consistent with related APIs.

## Test/Build Signals

Tests should include complete conversion, output truncation, invalid input, stateful encodings, explicit state reuse, and length-only behavior if the implementation allows a null destination.
