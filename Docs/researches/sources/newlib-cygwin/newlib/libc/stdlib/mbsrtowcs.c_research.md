# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbsrtowcs.c

## Purpose

`mbsrtowcs.c` implements restartable conversion from a NUL-terminated multibyte string to wide characters.

## Important APIs/Data Structures

- `_mbsrtowcs_r(struct _reent *r, wchar_t *dst, const char **src, size_t len, mbstate_t *ps)` is the reentrant worker.
- `mbsrtowcs(wchar_t *dst, const char **src, size_t len, mbstate_t *ps)` is the public wrapper.

## Control Flow

The reentrant function delegates to `_mbsnrtowcs_r()` with an effectively unbounded byte limit. The public wrapper delegates through `_REENT`.

## Dependencies

`mbsnrtowcs.c` supplies the bounded conversion worker; this file includes reentrancy, wide-character, stdlib, stdio, and errno declarations.

## Integration Points

This is the standard C99 restartable string conversion API and shares all decoding and pointer-update semantics with `mbsnrtowcs`.

## Risks

- Because it uses an unbounded byte count, callers must provide a valid NUL-terminated source string.
- All subtle state and error behavior is inherited from `_mbsnrtowcs_r()` and `_mbrtowc_r()`.

## Test/Build Signals

Tests should mirror `mbsnrtowcs` without the byte limit: complete strings, output truncation by `len`, length-only mode, invalid input, embedded NUL termination, and stateful encodings.
