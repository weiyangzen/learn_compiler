# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/memcmp.S

## Purpose
`memcmp.S` implements the Z8000 machine version of `memcmp`, comparing two byte ranges and returning zero, a positive value, or a negative value based on the first differing byte.

## Important APIs/data structures
The exported assembly symbol is `_memcmp`. The file has separate register conventions for segmented `__Z8001__` builds using register pairs such as `rr6`, `rr4`, and `rr2`, and unsegmented builds using `r7`, `r6`, and `r5`. It optionally reloads arguments from the stack under `__STD_CALL__`.

## Control flow
The function returns zero immediately for a zero length. It checks pointer alignment and uses byte compare instructions when either pointer is odd. When both pointers are even, it compares words with `cpsir`/`cpsir`-style instructions, then handles a trailing odd byte. On mismatch, it backs up to the differing byte, loads both bytes, subtracts them, and places the result in the ABI return register.

## Dependencies
The file depends on Z8000 assembler syntax, `__Z8001__` for segmented addressing, and `__STD_CALL__` for stack-based argument loading and return register choice.

## Integration points
The symbol is included by the Z8K `Makefile.inc` and supplies libc's standard `memcmp` backend for Z8000. It shares register and calling-convention patterns with the neighboring `memcpy`, `memmove`, and `memset` assembly files.

## Risks
The compare result must be based on unsigned byte values; changing load or subtraction behavior can break C library ordering semantics. Alignment transitions and pointer backtracking after block-compare instructions are architecture-specific and easy to misadjust. The high word of the length is ignored in the segmented path according to comments, which is an important size limitation.

## Test/build signals
Tests should compare equal buffers, first-byte differences, last-byte differences, zero length, odd and even pointer alignments, and odd lengths. Build coverage should include Z8001 and non-Z8001 plus `__STD_CALL__` and default calling conventions.
