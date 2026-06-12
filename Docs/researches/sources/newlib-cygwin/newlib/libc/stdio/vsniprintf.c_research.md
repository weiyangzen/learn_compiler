# Research: sources/newlib-cygwin/newlib/libc/stdio/vsniprintf.c

## Purpose

`vsniprintf.c` implements bounded integer-only string formatting for `va_list` callers. It is the `iprintf` counterpart to `vsnprintf.c`.

## Important APIs and Data Structures

- `_vsniprintf_r(struct _reent *, char *, size_t, const char *, va_list)` is the implementation.
- `vsniprintf(char *, size_t, const char *, va_list)` is the public wrapper.
- A synthetic `FILE f` is configured as `__SWR | __SSTR`.
- `f._bf._size` and `f._w` are set to `size - 1` when size is nonzero.

## Control Flow

The function rejects `size > INT_MAX` with `EOVERFLOW` and `EOF`. It formats into the caller buffer with `_svfiprintf_r()`, limiting writable bytes to leave space for a terminator. If the formatter reports a value less than `EOF`, errno is set to `EOVERFLOW`. When `size > 0`, it writes a trailing NUL at `f._p`.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `limits.h`, `stdarg.h`, `errno.h`, and `local.h`. It uses `_svfiprintf_r()` and `_REENT_ERRNO`.

## Integration Points

This is used by integer-only `sniprintf`-style APIs. It mirrors `vsnprintf.c` while selecting `_svfiprintf_r()`.

## Risks

The output count comes from an `int` formatter, so oversize outputs rely on formatter-specific negative values and errno handling. `size == 0` permits a `NULL` or unused destination and suppresses terminator writes.

## Test and Build Signals

Runtime signals include truncation with correct return semantics, NUL termination when size is positive, `EOVERFLOW` for excessive sizes, and integer-only conversions. Build signals include public wrapper selection under `_REENT_ONLY`.
