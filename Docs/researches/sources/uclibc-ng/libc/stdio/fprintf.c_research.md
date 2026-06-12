# Research: sources/uclibc-ng/libc/stdio/fprintf.c

## Purpose
Implements public `fprintf` as a variadic wrapper around `vfprintf`.

## Important APIs/Data Structures
`fprintf(FILE *stream, const char *format, ...)` starts a `va_list`, calls `vfprintf`, ends it, and returns the count/error.

## Control Flow
No parsing occurs locally; all work is delegated to the shared printf engine.

## Dependencies
Depends on `_stdio.h`, `<stdarg.h>`, `and vfprintf from _vfprintf.c` selector builds.

## Integration Points
Main public formatted-output entry for streams.

## Risks
Wrapper risk is low but must preserve `va_end` and hidden libc symbol visibility.

## Test/Build Signals
Tests should cover normal formatting, stream errors, and that return values match `vfprintf`.
