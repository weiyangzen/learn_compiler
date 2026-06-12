# Research: sources/newlib-cygwin/newlib/libc/stdio/vsnprintf.c

## Purpose

`vsnprintf.c` implements bounded full-format string formatting for `va_list` callers. It writes at most `size - 1` bytes, NUL-terminates when possible, and reports the formatter's return value.

## Important APIs and Data Structures

- `_vsnprintf_r(struct _reent *, char *, size_t, const char *, va_list)` is the implementation.
- `vsnprintf(char *, size_t, const char *, va_list)` is the public wrapper.
- Under `_NANO_FORMATTED_IO`, `vsniprintf` and `_vsniprintf_r` alias here.
- A synthetic `FILE f` represents the bounded string output stream.

## Control Flow

The implementation rejects `size > INT_MAX` with `EOVERFLOW` and `EOF`. It initializes `f` as a write string stream over the caller buffer, with writable capacity `size - 1` when `size` is nonzero. `_svfprintf_r()` performs formatting. If the return value is less than `EOF`, errno is set to `EOVERFLOW`. A terminator is written when `size > 0`.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `limits.h`, `stdarg.h`, `errno.h`, and `local.h`. It uses `_svfprintf_r()`, `_REENT_ERRNO`, and optional alias attributes.

## Integration Points

This is the bounded string wrapper for `vfprintf.c`. It is closely related to `vsprintf.c` and `vasnprintf.c`, and provides nano aliases for integer-only bounded formatting.

## Risks

The `FILE` internals use signed `int` sizes, so large `size_t` values are rejected. Correct behavior depends on `_svfprintf_r()` returning the would-have-written length even when truncating. The function must not write through `str` when `size == 0`.

## Test and Build Signals

Runtime signals include C99-style truncation behavior, NUL termination for positive sizes, no write for zero size, full conversion support, and overflow errno. Build signals include `_NANO_FORMATTED_IO` aliases and `_REENT_ONLY` wrapper control.
