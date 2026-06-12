# Research: sources/uclibc-ng/libc/stdio/fgetws.c

## Purpose
Implements `fgetws` and `fgetws_unlocked` for wide string line input.

## Important APIs/Data Structures
`fgetws_unlocked(wchar_t *ws, int n, FILE *stream)` reads wide chars until newline, WEOF, or capacity; thread builds wrap it.

## Control Flow
The loop calls `fgetwc_unlocked` while space remains, stores the wide char including newline, NUL-terminates if any char was read, and returns NULL for no characters.

## Dependencies
Depends on `_stdio.h` and `fgetwc_unlocked`.

## Integration Points
Wide string layer on top of the wide character input primitive.

## Risks
Edge cases mirror `fgets` plus multibyte decoding errors propagated by `fgetwc_unlocked`.

## Test/Build Signals
Tests should cover newline retention, small `n`, EOF before/after data, invalid encodings, and locked/unlocked forms.
