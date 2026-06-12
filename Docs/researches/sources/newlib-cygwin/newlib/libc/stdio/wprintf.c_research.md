# Research: sources/newlib-cygwin/newlib/libc/stdio/wprintf.c

## Purpose
`wprintf.c` provides the public and reentrant wide-character `printf` entry points that write formatted wide text to standard output.

## Important APIs/Data Structures
`_wprintf_r(struct _reent *, const wchar_t *, ...)` is the reentrant API. `wprintf(const wchar_t *, ...)` is compiled when `_REENT_ONLY` is not defined. Both use `va_list`, `wchar_t`, `_stdout_r(ptr)`, and `_vfwprintf_r`.

## Control Flow
Each entry point initializes the reentrancy object with `_REENT_SMALL_CHECK_INIT`, starts a variable-argument list, delegates all parsing and output to `_vfwprintf_r` against `_stdout_r(ptr)`, ends the argument list, and returns the delegated result.

## Dependencies
It depends on `_ansi.h`, `reent.h`, `stdio.h`, `wchar.h`, `stdarg.h`, `local.h`, `_vfwprintf_r`, and `_stdout_r`.

## Integration Points
This is a thin front door into the wide formatted-output engine. It binds `vfwprintf` behavior to the process or caller-supplied stdout stream while preserving newlib's reentrant API pattern.

## Risks
All format parsing, locale, conversion, locking, and stream errors are inherited from `_vfwprintf_r`; this file's direct risks are incorrect `va_list` lifetime or failure to initialize small reentrancy state. `_REENT_ONLY` changes whether the non-reentrant symbol exists.

## Test/Build Signals
Build signals are presence of `_wprintf_r` and optionally `wprintf`. Runtime signals are matching return values and stream effects with `_vfwprintf_r(stdout, ...)`, including negative returns on formatting or write errors.
