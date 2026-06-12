# Research: sources/newlib-cygwin/newlib/libc/stdlib/atoff.c

## Purpose
`atoff.c` implements the float-valued `atoff` conversion wrapper.

## Important APIs/Data Structures
`atoff(const char *s)` returns `strtof(s, NULL)`.

## Control Flow
The function directly delegates parsing to `strtof` with no end pointer and returns the resulting float.

## Dependencies
It depends on `stdlib.h`, `_ansi.h`, and `strtof`.

## Integration Points
It is the float companion to `atof`, sharing behavior with the standard `strtof` converter.

## Risks
Like `atof`, it discards end-position information. Range and invalid-input behavior are inherited from `strtof`.

## Test/Build Signals
Tests should compare `atoff` to `strtof(..., NULL)` for valid floats, invalid input, overflow, underflow, and whitespace handling.
