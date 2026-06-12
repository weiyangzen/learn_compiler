# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-armv6.S

## Purpose
Provides a high-performance ARMv6 `strcmp` using doubleword loads and ARMv6 byte-parallel arithmetic when alignment permits.

## Important APIs/Data Structures
Exports `strcmp` and defines several internal register roles for 64-bit aligned data (`data1a/data1b`, `data2a/data2b`) and 32-bit fallback data. The `strcmp_epilogue_aligned` macro locates the decisive byte using syndrome bits and endian-specific extraction.

## Control Flow
An optional first-byte precheck returns quickly for random first-character mismatches. The main path saves callee-saved registers, detects 8-byte alignment, compares two doublewords per loop with `uadd8`/`sel` zero-byte and difference syndromes, then falls back through 8-byte, 4-byte, and byte/shifted unaligned cases as needed. The epilogue computes the C `strcmp` result from the first differing or zero byte.

## Dependencies
Depends on ARMv6 ARM-state instructions such as `ldrd`, `uadd8`, `sel`, `clz`, and `rev`, plus the shared ARM assembly macros for endian shifts, function definition, and unwind CFI.

## Integration Points
Selected by `strcmp.S` for ARMv6-class configurations that are not using the v7 variant or the Thumb/M-profile variants. It integrates at the public libc `strcmp` symbol and must match generic string behavior.

## Risks
Risks concentrate in the alignment matrix, doubleword loads crossing inaccessible boundaries, callee-saved register restoration, and syndrome interpretation on big-endian versus little-endian builds. The optional `STRCMP_NO_PRECHECK` changes performance but should not change results.

## Test/Build Signals
Build signals are successful ARMv6 assembly with the expected ISA flags. Test signals should cover all source alignment combinations modulo 8, long equal strings, early mismatches, terminators inside a compared word, and big-endian builds if available.
