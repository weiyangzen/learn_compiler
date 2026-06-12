# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/memcpy.S

## Purpose
`memcpy.S` implements the Z8000 machine version of `memcpy`, copying a non-overlapping memory range and returning the destination pointer.

## Important APIs/data structures
The exported symbols are `_memcpy` and `memmove_entry`. `_memcpy` is the public entry point, while `memmove_entry` is an internal assembly label used by `memmove.S` when overlap analysis shows a forward copy is safe. Z8001 builds use segmented register pairs, while non-Z8001 builds use ordinary registers.

## Control flow
After setting up the return value and checking for zero length, execution reaches `memmove_entry`. The copy path checks destination and source alignment. If both are even, it copies an optional leading byte to align, copies words with `ldir`, and then copies a final byte for odd lengths. If either pointer is odd in a way that prevents word copying, it uses byte block copy `ldirb`.

## Dependencies
The implementation depends on Z8000 block move instructions, `__Z8001__` segmented mode, and optional `__STD_CALL__` stack argument loading. It is linked together with `memmove.S`, which references `memmove_entry`.

## Integration points
`Makefile.inc` includes this object in the Z8K libc build. `memmove.S` directly jumps to `memmove_entry` for non-destructive overlap cases, so the label is part of a local cross-file assembly contract.

## Risks
`memcpy` is undefined for overlapping ranges; only `memmove` should rely on the shared entry after proving forward copying is safe. Incorrect preservation of the original destination in the return register breaks callers. Alignment optimization must not lose a trailing byte or overrun when length is one.

## Test/build signals
Runtime tests should cover zero length, odd/even source and destination alignments, odd and even lengths, and returned pointer identity. Integration tests should verify `memmove` non-overlap and backward-overlap paths both link and behave correctly.
