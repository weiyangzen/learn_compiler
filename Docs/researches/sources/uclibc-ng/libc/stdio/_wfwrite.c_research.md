# Research: sources/uclibc-ng/libc/stdio/_wfwrite.c

## Purpose
Writes wide-character strings to wide-oriented streams by converting to multibyte output.

## Important APIs/Data Structures
`_wstdio_fwrite(const wchar_t *ws, size_t n, FILE *stream)` returns wide characters consumed.

## Control Flow
It handles fake `vswprintf` streams by copying wide chars directly; otherwise it transitions to wide writing and loops through `wcsnrtombs` into a small byte buffer, forwarding bytes to `__stdio_fwrite`.

## Dependencies
Depends on `_stdio.h`, `<wchar.h>`, multibyte conversion state, and buffered write helpers.

## Integration Points
Used by `_vfprintf.c` wide output and wide string output APIs.

## Risks
Partial byte write after conversion can make returned wide count inaccurate as noted in the source; encoding errors stop output.

## Test/Build Signals
Tests should cover normal wide output, fake wide string streams, stateful encodings, conversion errors, and partial write failures.
