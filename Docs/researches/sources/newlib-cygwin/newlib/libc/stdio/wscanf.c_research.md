# Research: sources/newlib-cygwin/newlib/libc/stdio/wscanf.c

## Purpose
`wscanf.c` provides the public and reentrant wide-character `scanf` entry points that read formatted wide input from standard input.

## Important APIs/Data Structures
`_wscanf_r(struct _reent *, const wchar_t *, ...)` is always provided; `wscanf(const wchar_t *, ...)` is emitted outside `_REENT_ONLY`. Both delegate to `_vfwscanf_r` on `_stdin_r(reent)` using `va_list`.

## Control Flow
Both functions initialize reentrancy state, start a variable argument list, call `_vfwscanf_r` with the current stdin stream and wide format string, close the argument list, and return the conversion count or error result.

## Dependencies
It includes `_ansi.h`, `reent.h`, `stdio.h`, `wchar.h`, `stdarg.h`, and `local.h`. Runtime dependencies are `_vfwscanf_r`, `_stdin_r`, `_REENT`, and `_REENT_SMALL_CHECK_INIT`.

## Integration Points
This file connects user-facing wide scanning APIs to the shared wide formatted-input engine. It follows the same reentrant/non-reentrant split used by other newlib stdio wrappers.

## Risks
The wrapper trusts `_vfwscanf_r` for input locking, conversion, locale, and error handling. Incorrect initialization or `va_list` handling would corrupt variadic reads. `_REENT_ONLY` builds intentionally omit `wscanf`, so callers must use `_wscanf_r`.

## Test/Build Signals
Build should expose `_wscanf_r` and, when configured, `wscanf`. Tests should compare behavior with `_vfwscanf_r(stdin, ...)`, including EOF, zero matches, and successful wide conversions.
