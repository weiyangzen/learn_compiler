# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/strcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/nds32/strcpy.S` is the NDS32 assembly implementation of the libc `strcpy` routine. It copies strings with an aligned word fast path and byte termination path.

## Important APIs and Data Structures

The exported symbol is `strcpy` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine preserves the destination in r3, checks combined source/destination alignment, loads source words, uses zero-byte detection before storing whole words, and switches to byte copy for the word containing NUL or unaligned cases.

## Dependencies

It depends on NDS32 assembly and standard r0/r1 argument convention.

## Integration Points

This routine is selected by the NDS32 `Makefile.inc` and becomes the target-specific libc definition of `strcpy`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The implementation assumes non-overlap and must not store a full word that contains the terminator before byte-copying the final bytes.

## Test and Build Signals

Build signals are successful assembly under the intended NDS32 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
