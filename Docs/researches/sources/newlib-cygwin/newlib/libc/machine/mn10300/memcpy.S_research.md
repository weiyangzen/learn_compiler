# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/memcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/memcpy.S` is the MN10300 assembly implementation of the libc `memcpy` routine. It copies memory using aligned 16-byte and 4-byte loops plus a byte tail.

## Important APIs and Data Structures

The exported symbol is `memcpy` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The function preserves the original destination in a register, tests source/destination alignment, copies four words per loop for large aligned ranges, then single words, then final bytes. It returns the original destination pointer.

## Dependencies

It depends on MN10300 calling convention, `__OPTIMIZE_SIZE__`, and generated debug-frame records.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `memcpy`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

As `memcpy`, overlapping ranges remain undefined. Alignment tests must include both source and destination, or word moves could fault or copy incorrect data.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
