# Research: sources/newlib-cygwin/newlib/libc/machine/mips/memcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/mips/memcpy.S` is the MIPS assembly implementation of the libc `memcpy` routine. It is a heavily tuned copy routine with optional prefetch, doubleword copies, overlap redirection, and MIPS revision-specific code paths.

## Important APIs and Data Structures

The exported symbol is `memcpy` or the target ABI spelling visible in the file. The key data structures are raw pointer/count arguments, byte registers, word registers, and any local masks used to detect zero bytes or replicate fill values.

## Control Flow

The file selects feature macros, defines copy chunk registers and endian-specific unaligned load/store helpers, handles small and unaligned prefixes, then enters unrolled word or doubleword loops with optional source and destination prefetch. Tail bytes are copied after the bulk loop.

## Dependencies

It depends on `machine/asm.h`, `machine/regdef.h`, `_MIPS_SIM`, `__mips`, `__mips_isa_rev`, endian macros, optional `ANDROID_CHANGES`, and prefetch instruction support.

## Integration Points

This routine is selected by the MIPS `Makefile.inc` and becomes the target-specific libc definition of `memcpy`. It integrates with generic callers through the standard C ABI, so return registers and preserved registers must match the architecture convention.

## Risks

The `prepare for store` prefetch hint can zero cache lines if the routine does not write the whole line, and overlapping buffers are undefined unless a memmove path is explicitly enabled. ISA revision and cache-line assumptions are high-risk tuning points.

## Test and Build Signals

Build signals are successful assembly under the intended MIPS multilib options. Runtime signals include generic libc string/memory tests covering zero lengths, unaligned pointers, aligned fast paths, terminators inside a word, and exact return values.
