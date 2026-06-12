# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/memcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/nds32/memcpy.S` is the NDS32 assembly implementation of the libc `memcpy` routine. It copies memory using word loops followed by byte tails.

## Important APIs and Data Structures

The exported symbol is `memcpy` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine returns immediately when source equals destination or size is zero. It preserves the destination pointer in r5, splits the count into word and byte counts, copies words with `lmw.bim`/`smw.bim`, then copies remaining bytes with post-increment byte loads and stores.

## Dependencies

It depends on NDS32 assembly, r0/r1/r2 argument convention, and is excluded for V3M by the build conditional.

## Integration Points

This routine is selected by the NDS32 `Makefile.inc` and becomes the target-specific libc definition of `memcpy`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The word loop does not test pointer alignment, so it relies on target support or ABI expectations for these accesses. Overlap remains undefined by `memcpy`.

## Test and Build Signals

Build signals are successful assembly under the intended NDS32 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
