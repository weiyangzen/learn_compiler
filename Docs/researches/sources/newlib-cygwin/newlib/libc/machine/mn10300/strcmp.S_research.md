# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/strcmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/strcmp.S` is the MN10300 assembly implementation of the libc `strcmp` routine. It compares two strings with aligned word checks followed by bytewise ordering.

## Important APIs and Data Structures

The exported symbol is `strcmp` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The optimized path checks combined alignment, compares words while equal, detects embedded NUL with the classic subtraction mask, and returns zero when equal through the terminator. Mismatch or unaligned input falls into a byte loop returning the difference between first mismatched bytes.

## Dependencies

It depends on MN10300 assembly, `__OPTIMIZE_SIZE__`, and `.debug_frame` sections.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `strcmp`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The word fast path can only decide equality or locate a need for byte comparison; returning from a word mismatch directly would violate `strcmp` ordering semantics.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
