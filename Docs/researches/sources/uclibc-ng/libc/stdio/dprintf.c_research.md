# Research: sources/uclibc-ng/libc/stdio/dprintf.c

## Purpose
Implements GNU `dprintf` as a variadic wrapper around `vdprintf`.

## Important APIs/Data Structures
`dprintf(int filedes, const char *format, ...)` starts a `va_list`, calls `vdprintf`, and returns its result.

## Control Flow
Compiled only under `__USE_GNU`; all formatting and fd stream setup is delegated.

## Dependencies
Depends on `<features.h>`, `_stdio.h`, `<stdarg.h>`, `and vdprintf` elsewhere in stdio.

## Integration Points
Public fd-targeted printf API using the shared printf engine.

## Risks
Correctness depends on `vdprintf`; this wrapper mainly risks feature-gate or va_list handling mistakes.

## Test/Build Signals
Tests should format to a pipe/temp fd, verify errors on bad fd, and confirm GNU-gated builds.
