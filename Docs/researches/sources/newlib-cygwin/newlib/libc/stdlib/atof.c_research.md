# Research: sources/newlib-cygwin/newlib/libc/stdlib/atof.c

## Purpose
`atof.c` implements `atof` by delegating to the more complete string-to-double converter.

## Important APIs/Data Structures
`atof(const char *s)` returns `strtod(s, NULL)`.

## Control Flow
The function performs no local parsing; it passes the string to `strtod` with a null end pointer and returns the converted double.

## Dependencies
It depends on `stdlib.h`, `_ansi.h`, and `strtod`.

## Integration Points
It exposes the historical ANSI conversion API while sharing all conversion behavior with `strtod`.

## Risks
`atof` offers no end-pointer diagnostics, so callers cannot distinguish no conversion from a legitimate zero. Range errors and locale/conversion details are inherited from `strtod`.

## Test/Build Signals
Tests should compare `atof` to `strtod(..., NULL)` for normal numbers, whitespace, invalid strings, overflow, and underflow.
