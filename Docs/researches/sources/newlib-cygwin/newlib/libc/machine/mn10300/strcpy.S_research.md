# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/strcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/strcpy.S` is the MN10300 assembly implementation of the libc `strcpy` routine. It copies a NUL-terminated string with a word fast path when source and destination are aligned.

## Important APIs and Data Structures

The exported symbol is `strcpy` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

After preserving the destination, the optimized path checks combined alignment, copies full words while zero-byte detection shows no terminator, and falls back to a byte loop that copies the final bytes including NUL. The original destination is returned.

## Dependencies

It depends on MN10300 assembly syntax, `__OPTIMIZE_SIZE__`, and debug-frame records.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `strcpy`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The fast path assumes non-overlap as required by `strcpy`. Word reads and stores must stop before copying past a word that contains NUL.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
