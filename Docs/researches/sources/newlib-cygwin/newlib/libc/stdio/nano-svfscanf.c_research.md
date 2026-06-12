# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-svfscanf.c

## Purpose
Builds the string-only nano `vfscanf` variant by defining `STRING_ONLY` and including `nano-vfscanf.c`.

## Important APIs/Data Structures
It contributes the string scanner variant by remapping refill and ungetc behavior through macros in `nano-vfscanf_local.h`.

## Control Flow
Compilation defines `STRING_ONLY`; the included scanner body then uses memory-backed input refill/ungetc paths instead of normal stream I/O.

## Dependencies
Depends on `nano-vfscanf.c`, `nano-vfscanf_local.h`, and string-mode macro remapping.

## Integration Points
Provides the narrow string-backed nano scan path used by `sscanf` and integer-only scanning variants.

## Risks
The file relies on C-file inclusion and macro-controlled symbol selection, so it is sensitive to include order and duplicate definitions.

## Test/Build Signals
Build signal is clean compilation of the string-only scanner object; runtime signal is sscanf-family behavior, especially end-of-string and pushback handling.
