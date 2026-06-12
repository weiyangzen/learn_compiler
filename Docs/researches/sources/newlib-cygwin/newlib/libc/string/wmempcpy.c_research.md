# Research: sources/newlib-cygwin/newlib/libc/string/wmempcpy.c

## Purpose
`wmempcpy` is the GNU extension version of `wmemcpy` that returns the pointer just past the copied wide-character range.

## Important APIs/Data Structures
Exports `wchar_t *wmempcpy(wchar_t *restrict d, const wchar_t *restrict s, size_t n)` with `_GNU_SOURCE` enabled before headers. It delegates to `mempcpy` with a byte count of `n * sizeof(wchar_t)`.

## Control Flow
The function performs no local loop. It calls `mempcpy`, whose return value is already `d + byte_count`, then casts that address to `wchar_t *`; for a correct byte count this corresponds to `d + n`.

## Dependencies
Includes `<_ansi.h>`, `<string.h>`, and `<wchar.h>`, with `_GNU_SOURCE` defined so the `mempcpy` prototype is visible. It depends on the libc GNU-extension `mempcpy` implementation.

## Integration Points
This file adds the wide-character companion for GNU `mempcpy` to newlib's string API surface and is useful for append-style construction of wide buffers.

## Risks
Like `wmemcpy`, overlap is not supported. Large counts can overflow the byte-size multiplication, and the end-pointer contract depends on `mempcpy` returning a byte pointer advanced by exactly the requested byte count.

## Test/Build Signals
Build signals are successful declaration/link of `mempcpy` under `_GNU_SOURCE`. Tests should confirm copied content, `d + n` return value, zero count returning `d`, embedded NULs, and non-overlap assumptions.
