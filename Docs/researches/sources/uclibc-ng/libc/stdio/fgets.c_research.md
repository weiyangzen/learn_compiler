# Research: sources/uclibc-ng/libc/stdio/fgets.c

## Purpose
Implements `fgets` and `fgets_unlocked` for narrow line input.

## Important APIs/Data Structures
`fgets_unlocked(char *s, int n, FILE *stream)` reads up to newline or `n-1`; thread builds wrap it with locked `fgets`.

## Control Flow
It rejects nonpositive `n` by returning NULL, then loops using buffer fast path or `__fgetc_unlocked`, stops on newline/EOF/error, NUL-terminates only if at least one byte was read.

## Dependencies
Depends on `_stdio.h` and `__fgetc_unlocked` from `fgetc.c`.

## Integration Points
Layered public string input on top of the byte input primitive.

## Risks
Edge cases are `n <= 0`, EOF before any byte, error after partial data, and preserving newline behavior.

## Test/Build Signals
Tests should cover small buffers, newline retention, EOF with/without partial data, errors, and locked/unlocked forms.
