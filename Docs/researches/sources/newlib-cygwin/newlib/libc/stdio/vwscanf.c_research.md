# Research: sources/newlib-cygwin/newlib/libc/stdio/vwscanf.c

## Purpose

`vwscanf.c` implements wide-character `vscanf` behavior by scanning from the reentrant stdin stream with a wide format string and `va_list`.

## Important APIs and Data Structures

- `_vwscanf_r(struct _reent *, const wchar_t *, va_list)` is the reentrant implementation.
- `vwscanf(const wchar_t *, va_list)` is the public wrapper.
- `_stdin_r(reent)` supplies the input stream.
- `__svfwscanf_r()` is the shared wide scanner engine.

## Control Flow

Both entry points initialize small reentrancy state, fetch stdin, and call `__svfwscanf_r()`. The delegated scanner handles wide format parsing, input reads, conversion, assignment, pushback, locking, and final return semantics.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `wchar.h`, `stdarg.h`, and `local.h`. Runtime dependencies are `_REENT_SMALL_CHECK_INIT`, `_stdin_r`, and `__svfwscanf_r`.

## Integration Points

This is the stdin wrapper for `vfwscanf.c`, analogous to `vscanf.c` for narrow input. It integrates with wide stream orientation and wide-character input handling in the shared scanner.

## Risks

The wrapper relies on `__svfwscanf_r()` for EOF versus match-failure behavior and for wide pushback correctness. If stdin has incompatible orientation or encoding state, failures surface from the scanner.

## Test and Build Signals

Runtime signals include correct wide scanning from stdin, assignment counts, EOF behavior, wide integer/string/scanset/floating conversions, and stream error propagation. Build signals include public wrapper control under `_REENT_ONLY`.
