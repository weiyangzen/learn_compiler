# Research: sources/newlib-cygwin/newlib/libc/string/wmemmove.c

## Purpose
`wmemmove` copies counted wide-character memory with overlap-safe semantics by delegating to byte-oriented `memmove`.

## Important APIs/Data Structures
Exports `wchar_t *wmemmove(wchar_t *d, const wchar_t *s, size_t n)`. Its data contract is the destination, source, and wide-element count converted to bytes.

## Control Flow
The function calls `memmove(d, s, n * sizeof(wchar_t))`, casts the returned pointer to `wchar_t *`, and returns it. Overlap direction and temporary-copy behavior are handled by `memmove`.

## Dependencies
Includes `<_ansi.h>`, `<string.h>`, and `<wchar.h>`. It depends on the target libc `memmove` implementation and `sizeof(wchar_t)`.

## Integration Points
This is the ISO C overlap-safe wide-memory move primitive and should remain consistent with `memmove` optimizations supplied by machine-specific newlib code.

## Risks
The main local risk is byte-count overflow from `n * sizeof(wchar_t)`. Correctness for overlapping ranges depends entirely on the underlying `memmove` implementation.

## Test/Build Signals
Build signal is link resolution of `memmove`. Tests should cover forward overlap, backward overlap, non-overlap, zero count, embedded NUL values, and return value identity.
