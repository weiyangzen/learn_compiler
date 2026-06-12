# Research: sources/newlib-cygwin/newlib/libc/stdlib/utoa.c

## Purpose
Implements non-ANSI unsigned integer to string conversion for bases 2 through 36.

## Important APIs/Data Structures
Exports `__utoa(unsigned, char *, int)` and `utoa(unsigned, char *, int)`. Uses a lowercase digit table.

## Control Flow
Invalid bases write an empty string and return `NULL`. Valid bases repeatedly divide by the base, stores remainders in reverse order, terminates, then reverses the string in place.

## Dependencies
Includes `<stdlib.h>` only.

## Integration Points
Provides a small utility conversion API likely used by legacy or embedded callers. It does not allocate and requires caller-provided storage.

## Risks
The caller must provide enough space. Output digits are lowercase; no prefix or sign is emitted.

## Test/Build Signals
Tests should cover value zero, bases 2, 10, 16, 36, invalid bases, and buffer contents after invalid input.
