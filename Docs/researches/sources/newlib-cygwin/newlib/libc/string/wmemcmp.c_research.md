# Research: sources/newlib-cygwin/newlib/libc/string/wmemcmp.c

## Purpose
`wmemcmp` lexicographically compares two counted wide-character memory regions without locale interpretation.

## Important APIs/Data Structures
Exports `int wmemcmp(const wchar_t *s1, const wchar_t *s2, size_t n)`. It uses direct `wchar_t` comparison and returns normalized `-1`, `0`, or `1` rather than arithmetic subtraction.

## Control Flow
The loop compares one wide element at a time for `n` iterations. At the first differing element it returns `1` if `*s1 > *s2` and `-1` otherwise; if the loop completes it returns `0`.

## Dependencies
Includes `<_ansi.h>` and `<wchar.h>`. There are no helper calls, locale hooks, or OS interfaces.

## Integration Points
This file supplies the ISO C wide-memory comparison primitive used anywhere newlib or applications need counted `wchar_t` ordering distinct from collation APIs such as `wcscoll`.

## Risks
It compares raw `wchar_t` values, so ordering depends on the target representation and does not match locale collation. Pointers must be valid for `n` elements even when `n == 0` according to the local documentation.

## Test/Build Signals
Build signal is compilation with `wchar_t`/`size_t` declarations. Tests should exercise equal buffers, first and later differences, signed/unsigned `wchar_t` edge values, embedded NULs, and `n == 0`.
