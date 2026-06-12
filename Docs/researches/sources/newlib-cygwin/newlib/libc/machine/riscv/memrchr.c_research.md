# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memrchr.c

## Purpose
Implements scalar RISC-V `memrchr` when vector assembly is not selected.

## Important APIs/Data Structures
Exports `memrchr`. Uses `MV_SZ`, `OFFSET`, `uintlslen_t`, `__libc_splat_byte`, `__libc_detect_null`, and optional Zbb reverse count-zero helpers.

## Control Flow
The routine starts at the final byte, checks alignment tail bytes backward, scans word chunks in reverse, handles Zilsd high/low halves, computes the last matching byte in a chunk, and finishes any residual bytes backward.

## Dependencies
Includes `sys/asm.h`, `stddef.h`, and `rv_string.h`; depends on Zilsd, Zbb, vector, and optimization macros.

## Integration Points
Pairs with `memrchr-asm.S` for vector-enabled fast builds.

## Risks
Risks include underflowing reverse pointers, choosing the wrong match when several bytes match, and endian/Zilsd byte-offset math.

## Test/Build Signals
Tests should include zero length, single-byte buffers, multiple matches, matches at both ends, all alignments, and high-bit search bytes.
