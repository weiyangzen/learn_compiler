# Research: sources/newlib-cygwin/newlib/libc/string/wmemchr.c

## Purpose
`wmemchr` scans a fixed-length wide-character memory region for the first occurrence of a target `wchar_t`, treating every wide value byte-for-byte as data and not as locale text.

## Important APIs/Data Structures
Exports `wchar_t *wmemchr(const wchar_t *s, wchar_t c, size_t n)`. The only state is the input pointer, target wide character, length, and loop index.

## Control Flow
A `for` loop checks exactly `n` elements, comparing `*s` with `c` before advancing `s`. On the first match it casts away the input `const` and returns the matching address; if no element matches it returns `NULL`.

## Dependencies
Includes `<_ansi.h>` and `<wchar.h>`. It has no OS or locale dependencies and does not call helper routines.

## Integration Points
This is the ISO C wide-memory analogue of `memchr` in newlib's string library, used by callers that operate on counted `wchar_t` buffers rather than NUL-terminated strings.

## Risks
The function trusts that `s` is valid for `n` wide elements; the source comment says `s` must be valid even for `n == 0`. The return type follows the C API by discarding constness, which can surprise callers if they write through a pointer derived from const storage.

## Test/Build Signals
Build signal is simple compilation in the libc string set. Tests should cover first-element match, later match, missing target, target NUL, non-character wide values, and zero-length searches.
