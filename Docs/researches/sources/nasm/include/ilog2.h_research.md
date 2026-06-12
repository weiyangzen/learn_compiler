# Research: sources/nasm/include/ilog2.h

## Purpose
`ilog2.h` supplies portable inline helpers for integer floor-log2 and power-of-two alignment validation across 32-bit and 64-bit values.

## Important APIs/Data Structures
- `ilog2_32()` and `ilog2_64()` return `x ? floor(log2(x)) : 0`.
- `alignlog2_32()` and `alignlog2_64()` return the log2 for power-of-two alignments or `-1` for invalid alignments.
- `ILOG2_C` can force out-of-line function generation.
- `defang_zero()` avoids undefined behavior for zero inputs in builtin/assembly paths.

## Control Flow
Compile-time feature tests choose C23 `stdc_leading_zeros`, compiler builtins, x86 inline assembly, MSVC bit-scan intrinsics, or a portable shift-round fallback. Alignment helpers check `v & (v-1)` before delegating.

## Dependencies
It includes `compiler.h` for integer types, inline linkage, attributes, `is_constant`, and likely/unlikely helpers.

## Integration Points
Used by instruction flags and general NASM utility code that needs compact alignment or logarithm computations without depending on libm.

## Risks
Builtin and inline assembly paths must handle zero safely. The MSVC `_BitScanReverse` branch for 32-bit appears suspicious because it returns `v` instead of the index on success, so that branch deserves review. Inline linkage must be correct for all configured compilers.

## Test/Build Signals
Unit tests should compare all values around powers of two, zero, and maximum values for 32/64-bit variants. Build matrix coverage should exercise at least one builtin path and the portable fallback.
