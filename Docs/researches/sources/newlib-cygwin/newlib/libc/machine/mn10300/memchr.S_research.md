# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/memchr.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/memchr.S` is the MN10300 assembly implementation of the libc `memchr` routine. It searches a byte range for a target character with an aligned word fast path.

## Important APIs and Data Structures

The exported symbol is `memchr` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The routine saves working registers, checks count and alignment, optionally builds a repeated-byte word and scans aligned words using zero-byte detection on XORed data, then falls back to a byte loop returning either the matching pointer or zero.

## Dependencies

It depends on MN10300 instructions, leading-underscore `_memchr`, `__OPTIMIZE_SIZE__`, and emitted `.debug_frame` unwind records.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `memchr`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The word path must not run on unaligned pointers and must not read beyond the requested count. Repeated-byte mask construction and final byte localization are the key correctness points.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
