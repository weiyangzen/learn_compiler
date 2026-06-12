# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-armv6m.S

## Purpose
Implements an efficient Thumb `strcmp` for ARMv6-M targets when the tiny ARMv4T byte loop is not preferred.

## Important APIs/Data Structures
Exports `strcmp` in Thumb mode. Uses `r0`/`r1` as pointers/result, `r2`/`r3` as loaded words or bytes, `r4` for zero-byte syndrome work, and `r5`/`r6` for constants `0x01010101` and `0x80808080`.

## Control Flow
The function checks whether both pointers are word-aligned. Aligned inputs use word loads and the classic subtract-and-mask zero-byte detector, then compare or extract bytes according to endian mode. Unaligned inputs use an unrolled byte loop that tests up to two bytes per iteration before returning the byte difference.

## Dependencies
Depends on ARMv6-M Thumb syntax and instructions, the local `def_fn` macro, and endian preprocessor symbols. It saves and restores `r4-r6` plus `lr` because the optimized path needs callee-saved registers.

## Integration Points
Included by `strcmp.S` for ARMv6-M speed-oriented builds. It supplies the public newlib `strcmp` symbol on Cortex-M0/M0+-style targets.

## Risks
The word path relies on aligned loads; a bad alignment test would fault on ARMv6-M. Endian-specific byte ordering and the conversion of nonzero `longjmp`-style boolean comparisons into C `strcmp` magnitude are also sensitive.

## Test/Build Signals
Assemble for `armv6-m`. Runtime tests should include unaligned pointers, word-aligned long strings, every byte position in a word containing the first NUL, and bytes with the high bit set.
