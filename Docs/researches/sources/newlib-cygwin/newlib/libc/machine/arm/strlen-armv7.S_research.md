# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strlen-armv7.S

## Purpose
Implements a high-performance Thumb-2/DSP-capable ARM `strlen` using 64-bit loads and byte-parallel zero detection.

## Important APIs/Data Structures
Exports `strlen`. The input pointer and result share `r0`; internal registers track the aligned source pointer, paired data words, `-1` and zero constants, and temporary syndrome values. Prologue/epilogue macros optionally handle pointer authentication leaf behavior.

## Control Flow
The routine aligns the starting address down to an 8-byte boundary, masks pre-start bytes for misaligned inputs, then loops over 32-byte chunks using `ldrd`, `uadd8`, and `sel` to detect zero bytes. On finding a zero, it selects the half-word, reverses for little-endian, counts leading zeros, and converts bit position to byte length.

## Dependencies
Depends on `arm-acle-compat.h`, `arm_asm.h`, Thumb-2 syntax, byte SIMD/DSP instructions, `pld`, `ldrd`, `clz`, and endian macros. It is intended for ARMv6T2/ARMv7E-M/AArch32-compatible profiles with the required features.

## Integration Points
Included by `strlen.S` for speed builds with Thumb-2 and DSP support. It supplies the public libc `strlen` symbol for those ARM configurations.

## Risks
Risks include reading before the logical pointer after aligning down, page-boundary access behavior, architecture feature mismatches, endian handling in the final `clz`, and keeping CFI/prologue macros in sync.

## Test/Build Signals
Build signals are successful assembly only for targets with required Thumb-2/DSP features. Runtime tests should cover every initial alignment modulo 8, long strings crossing 32-byte loop boundaries, empty strings, and NUL bytes in each lane.
