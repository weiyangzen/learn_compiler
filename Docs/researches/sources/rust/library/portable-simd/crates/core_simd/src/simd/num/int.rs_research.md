# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/num/int.rs

## Purpose
This file defines signed-integer SIMD extension methods for casting, saturating arithmetic, absolute values, signs, reductions, byte/bit operations, and bit counts.

## Important APIs/Data Structures
`SimdInt` is a sealed trait with associated types `Mask`, `Scalar`, `Unsigned`, and `Cast<T>`. Implementations are generated for signed integer vector types `i8`, `i16`, `i32`, `i64`, and `isize`, each paired with its same-width unsigned vector.

## Control Flow
`cast` calls `simd_as`. Saturating add/sub call SIMD saturating intrinsics. `abs` and `saturating_abs` use arithmetic shifts to derive a sign mask and two's-complement transformations. `abs_diff` computes max minus min and casts to unsigned. Reductions call SIMD reduce intrinsics. Byte and bit operations call bswap, bitreverse, and unsigned count helpers after casting.

## Dependencies
It depends on the numeric module sealing trait, `Mask`, `Select`, `Simd`, `SimdCast`, `SimdElement`, `SimdOrd`, `SimdPartialOrd`, `SimdUint`, and SIMD intrinsics.

## Integration Points
Signed numeric APIs are available through `simd::num` and the prelude. They support examples and generic numeric code, and they compose with comparison, selection, unsigned numeric traits, and operators.

## Risks
Signed edge cases are central: `MIN.abs()` wraps to `MIN`, while saturating variants return `MAX`. Arithmetic right shift assumptions and casts to unsigned must stay aligned with Rust semantics. Reductions use wrapping arithmetic for sums/products.

## Test/Build Signals
Tests should cover `MIN`/`MAX` edge cases, saturating operations, signs, reductions, bit counts, byte swaps, reverse bits, and casts across element types.
