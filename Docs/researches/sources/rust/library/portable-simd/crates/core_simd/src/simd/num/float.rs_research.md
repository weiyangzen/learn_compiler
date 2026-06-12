# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/num/float.rs

## Purpose
This file defines floating-point SIMD extension methods for casting, bit reinterpretation, classification, sign handling, min/max/clamp, and reductions.

## Important APIs/Data Structures
`SimdFloat` is a sealed trait with associated types `Mask`, `Scalar`, `Bits`, and `Cast<T>`. Implementations are generated for `Simd<f16, N>`, `Simd<f32, N>`, and `Simd<f64, N>`, using unsigned integer bit-vector types and signed mask element types.

## Control Flow
`cast` normally uses `simd_as`, with an aarch64 workaround that resizes unsupported lane counts to supported powers and resizes back. `to_int_unchecked` calls `simd_cast` under caller-provided safety invariants. `to_bits` and `from_bits` transmute vector representations after size assertions. Classification methods combine comparisons and bit operations. Reductions use ordered SIMD intrinsics for sum/product, scalar fallback on i586 without SSE2, and array folds for min/max because a suitable LLVM intrinsic is unavailable.

## Dependencies
It depends on `Simd`, `Mask`, `Select`, `SimdCast`, `SimdElement`, comparison traits, SIMD intrinsics, `FloatToInt`, and unsigned integer SIMD operations.

## Integration Points
The trait backs float methods used by examples and downstream numeric code, including `abs`, `recip`, degree/radian conversion, sign checks, `is_nan`, `is_finite`, `copysign`, `simd_min`, `simd_max`, `simd_clamp`, and lane reductions.

## Risks
Unsafe casts and transmutes depend on vector size and element compatibility. The aarch64 workaround exists for a known LLVM issue and should be revisited with compiler upgrades. NaN, signed zero, subnormal, and i586 behavior are deliberately special and can regress across targets.

## Test/Build Signals
Tests should cover casts, unchecked conversion safety preconditions, bit roundtrips, NaN/sign/subnormal classification, min/max/clamp semantics, reductions, aarch64 lane counts, and i586 non-SSE2 behavior.
