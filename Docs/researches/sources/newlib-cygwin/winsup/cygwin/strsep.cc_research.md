# Research: sources/newlib-cygwin/winsup/cygwin/strsep.cc

## Purpose
This file provides the BSD `strsep` tokenization function for Cygwin. It splits a mutable string in place at any delimiter character and returns one token per call.

## Important APIs/data structures
- Exported API: `strsep(char **stringp, const char *delim)`.
- Local variables track the current source pointer, delimiter scan pointer, current source character, current delimiter character, and token start.

## Control flow
If `*stringp` is null, the function returns null. Otherwise it remembers the current token start, scans the source one byte at a time, and for each byte scans the delimiter string. On delimiter match, it either sets the next source pointer to null for string terminator or overwrites the delimiter byte with `'\0'`, stores the next position back into `*stringp`, and returns the token start.

## Dependencies
The file only includes `<stdio.h>` and otherwise uses plain C string/pointer operations. It is standalone and does not depend on Cygwin runtime internals.

## Integration points
This function supplies libc-compatible tokenization behavior to callers that need empty-field-preserving splitting. It differs from `strtok` by being reentrant via caller-owned state and by returning empty tokens between adjacent delimiters.

## Risks
The function mutates the input string and requires a writable buffer. A null `delim` pointer is not guarded. As a byte-oriented function, it does not understand multibyte character boundaries.

## Test/build signals
Tests should cover null `*stringp`, empty delimiter string, adjacent delimiters, leading/trailing delimiters, no delimiter match, delimiter at final byte, and repeated calls until null. Build validation is minimal because the file is self-contained.
