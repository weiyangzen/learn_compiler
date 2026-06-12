# Research: sources/newlib-cygwin/newlib/libc/machine/mips/strcmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mips/strcmp.S` is the MIPS assembly implementation of the libc `strcmp` routine. It compares strings using a 32-byte unrolled aligned word loop and a byte loop fallback.

## Important APIs and Data Structures

The exported symbol is `strcmp` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine checks whether both pointers are word-aligned. Aligned strings use word loads, zero-byte detection masks, and mismatch localization via CLZ, EXT, or shifts depending on ISA features and endianness. Unaligned or final comparisons use an unrolled byte loop and return the unsigned byte difference.

## Dependencies

It depends on `machine/asm.h`, `machine/regdef.h`, `_MIPS_SIM`, `__mips_isa_rev`, byte-order macros, and optional `ENABLE_CLZ`.

## Integration Points

This routine is selected by the MIPS `Makefile.inc` and becomes the target-specific libc definition of `strcmp`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

Endian-specific mismatch extraction is fragile: returning the wrong byte difference still passes equality tests but fails ordering tests. The code also assumes aligned word loads are safe once both pointers are aligned.

## Test and Build Signals

Build signals are successful assembly under the intended MIPS multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
