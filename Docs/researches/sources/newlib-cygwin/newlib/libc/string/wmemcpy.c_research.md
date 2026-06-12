# Research: sources/newlib-cygwin/newlib/libc/string/wmemcpy.c

## Purpose
`wmemcpy` copies a counted number of wide characters and returns the destination pointer, relying on byte-oriented `memcpy` for the actual transfer.

## Important APIs/Data Structures
Exports `wchar_t *wmemcpy(wchar_t *restrict d, const wchar_t *restrict s, size_t n)`. The only transformation is multiplying `n` by `sizeof(wchar_t)` before calling `memcpy`.

## Control Flow
The function immediately calls `memcpy(d, s, n * sizeof(wchar_t))`, casts the result back to `wchar_t *`, and returns it. It inherits `memcpy`'s non-overlap requirement.

## Dependencies
Includes `<_ansi.h>`, `<string.h>`, and `<wchar.h>`. It depends on the libc `memcpy` implementation and the target's `wchar_t` size.

## Integration Points
This is the ISO C wide-memory copy primitive in the string library and is a thin adapter from the generic byte-copy path to the wide-character API.

## Risks
Overlapping source and destination are undefined because `memcpy` is used rather than `memmove`. Very large `n` values can overflow the `n * sizeof(wchar_t)` byte count on narrow `size_t` targets.

## Test/Build Signals
Build signal is link resolution of `memcpy`. Tests should cover normal copies, embedded NULs, zero elements, return value identity, non-overlap behavior, and a separate overlap test that documents undefined behavior rather than relying on it.
