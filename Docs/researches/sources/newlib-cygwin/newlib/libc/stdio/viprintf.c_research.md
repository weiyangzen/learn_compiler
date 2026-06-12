# Research: sources/newlib-cygwin/newlib/libc/stdio/viprintf.c

## Purpose

`viprintf.c` implements integer-only `vprintf` behavior: formatting a `va_list` to standard output without floating-point conversion support.

## Important APIs and Data Structures

- `_viprintf_r(struct _reent *, const char *, va_list)` is the reentrant implementation.
- `viprintf(const char *, va_list)` is the public wrapper when `_REENT_ONLY` is not set.
- `_stdout_r(reent)` supplies the destination stream.

## Control Flow

Both entry points initialize small reentrancy state with `_REENT_SMALL_CHECK_INIT()`, fetch the reentrant stdout stream, and call `_vfiprintf_r()`. All parsing, conversion, locking, and writing are handled by the integer-only formatter generated from `vfiprintf.c`.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdarg.h`, and `local.h`. It calls `_REENT_SMALL_CHECK_INIT`, `_stdout_r`, and `_vfiprintf_r`.

## Integration Points

This is the stdout wrapper for the integer-only formatted-output family. It parallels `vprintf.c`, but targets `_vfiprintf_r()` instead of `_vfprintf_r()`.

## Risks

Behavior depends almost entirely on `_vfiprintf_r()`. The wrapper must initialize reent state before accessing stdout. Floating formats are not handled unless build configuration aliases integer-only symbols to full-format implementations elsewhere.

## Test and Build Signals

Runtime signals include writing formatted integer output to stdout, correct propagation of `_vfiprintf_r()` return values and errors, and no floating formatter linkage in integer-only builds. Build signals include public wrapper omission under `_REENT_ONLY`.
