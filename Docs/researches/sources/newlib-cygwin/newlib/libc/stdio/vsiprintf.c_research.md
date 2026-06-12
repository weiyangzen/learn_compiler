# Research: sources/newlib-cygwin/newlib/libc/stdio/vsiprintf.c

## Purpose

`vsiprintf.c` implements unbounded integer-only string formatting for `va_list` callers. It is the `iprintf` counterpart to `vsprintf.c`.

## Important APIs and Data Structures

- `_vsiprintf_r(struct _reent *, char *, const char *, va_list)` is the implementation.
- `vsiprintf(char *, const char *, va_list)` is the public wrapper.
- A synthetic `FILE f` uses `__SWR | __SSTR`.
- `f._bf._size` and `f._w` are set to `INT_MAX`.

## Control Flow

The implementation points the synthetic stream buffer and current pointer at the caller-provided `str`, gives it effectively unbounded capacity within `int`, and calls `_svfiprintf_r()`. After formatting, it writes a NUL terminator at the current output pointer and returns the formatter result.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `limits.h`, `stdarg.h`, and `local.h`. It depends on `_svfiprintf_r()` for actual formatting.

## Integration Points

This wrapper serves callers of `siprintf`-style APIs and shares the same synthetic string stream contract as `vsprintf.c`, selecting the integer-only engine.

## Risks

Like `vsprintf`, there is no caller-visible buffer size, so overflow of the provided destination is possible if callers underestimate output length. The stream size is capped at `INT_MAX`, matching stdio internals rather than `size_t`.

## Test and Build Signals

Runtime signals include correct integer-only formatting, NUL termination, and return lengths. Build signals include linkage to `_svfiprintf_r()` and public wrapper control under `_REENT_ONLY`.
