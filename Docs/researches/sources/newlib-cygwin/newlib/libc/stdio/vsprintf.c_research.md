# Research: sources/newlib-cygwin/newlib/libc/stdio/vsprintf.c

## Purpose

`vsprintf.c` implements unbounded full-format string formatting for `va_list` callers. It writes formatted output to caller storage and appends a NUL terminator.

## Important APIs and Data Structures

- `_vsprintf_r(struct _reent *, char *, const char *, va_list)` is the implementation.
- `vsprintf(char *, const char *, va_list)` is the public wrapper.
- Under `_NANO_FORMATTED_IO`, `vsiprintf` and `_vsiprintf_r` alias here.
- A synthetic `FILE f` uses `__SWR | __SSTR` and `INT_MAX` capacity.

## Control Flow

The implementation points the synthetic stream at `str`, sets writable size to `INT_MAX`, and calls `_svfprintf_r()`. It then writes a terminator at `f._p` regardless of the return value and returns the formatter result.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `limits.h`, `stdarg.h`, and `local.h`. It uses `_svfprintf_r()` and optional alias attributes.

## Integration Points

This is the unbounded string-output wrapper for the full `vfprintf.c` engine. It is the full-format counterpart to `vsiprintf.c`.

## Risks

The API has no buffer length, so caller buffer overflow is possible. The unconditional terminator write assumes `f._p` remains valid even after formatting errors. Nano aliasing can route integer-only names to this full formatter.

## Test and Build Signals

Runtime signals include correct formatting and NUL termination for full conversions, return value propagation, and behavior under large output sizes. Build signals include nano aliases and `_REENT_ONLY` public wrapper handling.
