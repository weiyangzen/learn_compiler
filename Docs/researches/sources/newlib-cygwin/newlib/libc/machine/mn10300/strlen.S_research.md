# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/strlen.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/strlen.S` is the MN10300 assembly implementation of the libc `strlen` routine. It computes string length with an optional aligned word scan for the first word containing NUL.

## Important APIs and Data Structures

The exported symbol is `strlen` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine saves the start pointer, optionally scans aligned words with zero-byte detection, then finishes with a byte loop until NUL and subtracts the start address from the final pointer.

## Dependencies

It depends on MN10300 assembly, `__OPTIMIZE_SIZE__`, and `.debug_frame` metadata.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `strlen`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The length result depends on subtracting pointers after the byte loop reaches exactly the terminator. Word scanning must only run when aligned and must transfer to byte mode at the word containing NUL.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
