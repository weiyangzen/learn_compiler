# Research: sources/newlib-cygwin/newlib/libc/stdio/vscanf.c

## Purpose

`vscanf.c` implements full-format `vscanf` by forwarding a `va_list` scan to the reentrant stdin stream.

## Important APIs and Data Structures

- `_vscanf_r(struct _reent *, const char *, va_list)` is the reentrant implementation.
- `vscanf(const char *, va_list)` is the public wrapper.
- Under `_NANO_FORMATTED_IO`, `viscanf` and `_viscanf_r` alias to these symbols.
- `_stdin_r(reent)` supplies the input `FILE`.

## Control Flow

Both entry points initialize small reentrancy state, fetch stdin, and call `__svfscanf_r()`. The shared scanner performs format parsing, input consumption, conversion, assignment, pushback, and final return selection.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdarg.h`, and `local.h`. It calls `_REENT_SMALL_CHECK_INIT`, `_stdin_r`, and `__svfscanf_r`, with optional alias attributes for nano formatted I/O.

## Integration Points

This is the stdin wrapper for the full narrow scanner in `vfscanf.c`. It parallels `viscanf.c`, which targets the integer-only scanner.

## Risks

The wrapper relies on `__svfscanf_r()` to distinguish EOF from match failure and to maintain assignment counts. Nano aliasing changes which symbol users reach for integer-only names.

## Test and Build Signals

Runtime signals include correct scanning from stdin, full numeric and string conversion support, EOF and match-failure return behavior, and propagation of stream errors. Build signals include alias behavior under `_NANO_FORMATTED_IO` and public wrapper exclusion under `_REENT_ONLY`.
