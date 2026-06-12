# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/strcmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/nds32/strcmp.S` is the NDS32 assembly implementation of the libc `strcmp` routine. It compares aligned strings word-at-a-time with a byte fallback.

## Important APIs and Data Structures

The exported symbol is `strcmp` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine tests combined alignment, compares initial and subsequent words, uses the classic `((x - 0x01010101) & ~x & 0x80808080)` test to detect NUL, returns zero when equal through NUL, and falls back to a byte loop for mismatches or unaligned input.

## Dependencies

It depends on NDS32 load/store and immediate-building instructions.

## Integration Points

This routine is selected by the NDS32 `Makefile.inc` and becomes the target-specific libc definition of `strcmp`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The word mismatch path must fall back to byte comparison to return the first differing byte. Alignment and endian behavior of word loads influence correctness.

## Test and Build Signals

Build signals are successful assembly under the intended NDS32 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
