# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfscanf_i.c

## Purpose
Implements nano scanf character, string, scanset, and integer conversions.

## Important APIs/Data Structures
Exports `_scanf_chars` and `_scanf_i`. Important state includes `flags`, `base`, `width`, `nassigned`, `nread`, `ccltab`, `code`, `buf`, and refill/ungetc callbacks in `struct _scan_data_t`.

## Control Flow
`_scanf_chars` handles `%c`, `%s`, and `%[` by applying width, whitespace policy, scanset tables, and assignment suppression. `_scanf_i` reads sign/base/prefix/digits into the internal buffer, handles `%i` base detection and pointer syntax, converts with integer conversion routines, stores through the requested pointer type, and pushes back the first non-matching character.

## Dependencies
Depends on `__sccl`, ctype whitespace checks, `memchr`, integer conversion support, and callback-based refill/ungetc.

## Integration Points
Called by `nano-vfscanf.c` once the main loop has identified a non-floating input conversion.

## Risks
Width accounting, scanset negation/ranges, assignment suppression, and integer base prefix handling are common scanf compatibility traps. Buffer bounds must be respected while still leaving room for terminators.

## Test/Build Signals
Tests should cover `%c`, `%s`, `%[...]`, `%d`, `%i`, `%o`, `%u`, `%x`, `%p`, length modifiers, suppressed assignments, width-limited input, EOF, and invalid digit sequences.
