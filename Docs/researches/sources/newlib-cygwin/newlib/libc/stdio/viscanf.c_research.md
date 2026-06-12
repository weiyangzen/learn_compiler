# Research: sources/newlib-cygwin/newlib/libc/stdio/viscanf.c

## Purpose

`viscanf.c` implements integer-only `vscanf` behavior. It scans standard input according to a format string and stores results through a `va_list`, excluding floating-point conversions.

## Important APIs and Data Structures

- `_viscanf_r(struct _reent *, const char *, va_list)` is the reentrant implementation.
- `viscanf(const char *, va_list)` is the public wrapper.
- `_stdin_r(reent)` supplies the input stream.
- `__svfiscanf_r()` is the integer-only scanner engine.

## Control Flow

Both entry points initialize small reentrancy state, fetch stdin, and invoke `__svfiscanf_r()` with the format and argument list. The scanner engine handles all format parsing, input consumption, pushback, conversion, and assignment counting.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdarg.h`, and `local.h`. It calls `_REENT_SMALL_CHECK_INIT`, `_stdin_r`, and `__svfiscanf_r`.

## Integration Points

This wrapper is the stdin entry for the integer-only scanning family. It parallels `vscanf.c`, which routes to the full scanner.

## Risks

Return semantics come from `__svfiscanf_r()`, so EOF and match-failure behavior must remain compatible with public scanf expectations. Floating conversion specifiers are unsupported in the intended integer-only engine and depend on build-time aliasing if nano mode changes symbol mapping elsewhere.

## Test and Build Signals

Runtime signals include correct assignment counts from stdin, EOF return when no fields are assigned, and successful integer/string/scanset conversions. Build signals include linkage to integer-only scanner symbols and `_REENT_ONLY` wrapper selection.
