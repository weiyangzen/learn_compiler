# Research: sources/newlib-cygwin/newlib/libc/stdio/vprintf.c

## Purpose

`vprintf.c` implements full-format `vprintf` behavior by forwarding `va_list` output to the reentrant stdout stream.

## Important APIs and Data Structures

- `_vprintf_r(struct _reent *, const char *, va_list)` is the reentrant implementation.
- `vprintf(const char *, va_list)` is the public wrapper.
- Under `_NANO_FORMATTED_IO`, `viprintf` and `_viprintf_r` alias to these symbols.
- `_stdout_r(reent)` supplies the destination `FILE`.

## Control Flow

The public and reentrant paths initialize small reentrancy state, fetch stdout, and delegate to `_vfprintf_r()`. The file contains no local formatting logic; all stream locking, orientation, conversion, and writes occur in `vfprintf.c`.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdarg.h`, and `local.h`. Runtime dependencies are `_REENT_SMALL_CHECK_INIT`, `_stdout_r`, `_vfprintf_r`, `_REENT`, and optional alias attributes.

## Integration Points

This is the stdout convenience wrapper for the full narrow formatted-output engine. It is the full-format counterpart to `viprintf.c`.

## Risks

The main risk is alias configuration: nano builds intentionally collapse integer-only names onto this implementation. The wrapper must not bypass reentrancy initialization before resolving stdout.

## Test and Build Signals

Runtime signals include correct stdout output for full printf formats, return value propagation, and stream error propagation. Build signals include `_NANO_FORMATTED_IO` aliases and `_REENT_ONLY` exclusion of public wrappers.
