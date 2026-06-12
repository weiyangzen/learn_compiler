# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/memcmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/memcmp.S` is the MN10300 assembly implementation of the libc `memcmp` routine. It compares two byte ranges, using word equality checks before bytewise difference calculation.

## Important APIs and Data Structures

The exported symbol is `memcmp` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

After saving registers, the optimized path checks both pointers for word alignment and compares full words while equal. Any mismatch or short tail is handled by a byte loop that returns the unsigned byte difference; equal ranges return zero.

## Dependencies

It depends on MN10300 assembler syntax, `__OPTIMIZE_SIZE__`, and `.debug_frame` metadata.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `memcmp`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

Returning signed differences from byte loads requires zero-extension through `movbu`. The fast path must fall back before reporting a word-level difference so the first differing byte determines the result.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
