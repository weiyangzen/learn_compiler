# Research: sources/newlib-cygwin/newlib/libc/machine/h8300/memcpy.S

## Purpose
Implements H8/300 `memcpy`, with an H8SX fast path using `movmd` and a generic backward-copy implementation for other variants.

## Important APIs/Data Structures
Exports `_memcpy`. It uses aliases from `defines.h`; H8SX uses `er4-er6` temporaries and `movmd.b`/`movmd.l`, while generic code uses logical pointer registers `A0P/A1P/A2P/A3P`.

## Control Flow
H8SX checks size and alignment, copies leading byte/word to align, bulk-copies longwords, then handles trailing bytes. Non-H8SX computes end pointers and copies backward in word or byte loops depending on alignment.

## Dependencies
Depends on `setarch.h`, `defines.h`, H8 architecture macros, and instructions such as `movmd` on H8SX.

## Integration Points
Built by H8 `Makefile.inc` as the target `memcpy` implementation.

## Risks
Backward copying is unusual for `memcpy` but valid for non-overlap; it may mask overlap bugs differently than generic code. H8SX threshold/alignment logic and normal/extended pointer widths are sensitive.

## Test/Build Signals
Test across H8 variants with zero, small, large, aligned, unaligned, and return-pointer cases. Compare against generic `memcpy`.
