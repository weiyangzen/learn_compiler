# Research: sources/uclibc-ng/libc/stdio/asprintf.c

## Purpose
Implements GNU `asprintf` as a variadic wrapper around `vasprintf` when supported.

## Important APIs/Data Structures
`asprintf(char **buf, const char *format, ...)` creates a `va_list`, calls `vasprintf`, ends the list, and returns its result.

## Control Flow
Compiled only under `__USE_GNU` and `__STDIO_HAS_VSNPRINTF`; otherwise skipped with a warning.

## Dependencies
Depends on `<features.h>`, `_stdio.h`, `<stdarg.h>`, `and vasprintf` from the broader stdio implementation.

## Integration Points
Public GNU allocation-formatting API layered on vsnprintf/vasprintf support.

## Risks
Availability is configuration-dependent; callers need GNU feature macros and vsnprintf-capable stdio.

## Test/Build Signals
Tests should check successful allocation, formatting, failure propagation, and builds without vsnprintf support.
