# Research: sources/newlib-cygwin/newlib/libc/machine/mn10300/strchr.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mn10300/strchr.S` is the MN10300 assembly implementation of the libc `strchr` routine. It searches a NUL-terminated string for a byte, including the terminator when the search byte is zero.

## Important APIs and Data Structures

The exported symbol is `strchr` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The optimized path checks word alignment, builds stack data containing the target byte, scans words for either NUL or target-byte matches using zero-byte detection, then falls back to a byte loop that returns the matching pointer or zero.

## Dependencies

It depends on MN10300 stack/register conventions, `__OPTIMIZE_SIZE__`, and emitted debug-frame metadata.

## Integration Points

This routine is selected by the MN10300 `Makefile.inc` and becomes the target-specific libc definition of `strchr`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The routine has two simultaneous stop conditions: target found and string terminator found. Word-level masks must distinguish them so searching for zero returns the terminator pointer.

## Test and Build Signals

Build signals are successful assembly under the intended MN10300 multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
