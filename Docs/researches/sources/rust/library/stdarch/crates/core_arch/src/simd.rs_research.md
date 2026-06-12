# Research: sources/rust/library/stdarch/crates/core_arch/src/simd.rs

## Purpose

This file defines internal `#[repr(simd)]` vector and mask building blocks used by `core_arch` intrinsic wrappers. It centralizes generic SIMD lane storage, construction, debug formatting, equality, bit reinterpretation for floating-point vectors, and a broad set of architecture-neutral type aliases for common vector widths.

## Important APIs and Data Structures

- `simd_imax<T>` and `simd_imin<T>` are unsafe const helpers that compute per-lane integer maxima/minima through compiler SIMD intrinsics: `simd_gt` or `simd_lt` followed by `simd_select`.
- `unsafe trait SimdElement` marks lane types whose all bit patterns are valid. Its `ZERO` constant is produced with `mem::zeroed`, so the trait is intentionally unsafe and is implemented only for integer and floating lane primitives visible in this file.
- `Simd<T, const N: usize>` is the primary `#[repr(simd)]` wrapper over `[T; N]`. It provides `ZERO`, `from_array`, `splat`, `extract_dyn`, `as_array`, manual `Clone`, const `PartialEq`, and `Debug`.
- Fixed-arity `Simd::new` constructors exist for lane counts 1, 2, 4, 8, 16, and 32.
- `Simd<f16/f32/f64, N>::to_bits` and `from_bits` reinterpret floating vectors as same-width unsigned integer vectors using size assertions and `transmute_copy`.
- `SimdM<T, const N: usize>` is the mask-vector companion. It stores mask lanes in integer element types, converting bools to either zero or all-one bit patterns with `bool_to_internal`.
- Type aliases such as `u8x16`, `i32x4`, `f64x2`, `m8x16`, and larger 256-, 512-, and 1024-bit aliases provide local names consumed by architecture modules.
- `debug_simd_finish` preserves tuple-style debug output by feeding lane references to `Formatter::debug_tuple_fields_finish`.

## Control Flow

Construction is direct: array constructors store the lane array, splat delegates to `crate::intrinsics::simd::simd_splat`, and mask arrays loop over boolean inputs to build internal all-zero/all-one lane values. Dynamic extraction checks `index < N`, then calls `simd_extract_dyn`. Equality and debug formatting convert the SIMD wrapper back to an array reference with pointer casts and compare or format the lanes.

The floating `to_bits`/`from_bits` helpers first assert that the source and destination vector sizes match, then copy the raw representation through `transmute_copy`. The min/max helpers create a lane mask from a comparison intrinsic and select the appropriate lane from the two inputs.

## Dependencies

This file depends on compiler intrinsics under `crate::intrinsics::simd`, core formatting and comparison traits, `crate::mem` utilities including `MaybeUninit`, `zeroed`, and `transmute_copy`, `crate::array::from_fn`, and unstable const features annotated with `#[rustc_const_unstable(feature = "stdarch_const_helpers", issue = "none")]`.

## Integration Points

The type aliases are the internal ABI bridge for architecture-specific intrinsic modules, including wasm relaxed SIMD wrappers that accept or return `simd::i8x16`, `simd::f32x4`, and related vector types before converting to public `v128` values. The `SimdElement` validity contract supports safe zero constants and mask construction used throughout `core_arch`. The debug and equality implementations also support test code that compares vectors at runtime or in const contexts.

## Risks

The largest risk is representation correctness: `#[repr(simd)]`, pointer casts in `as_array`, and `transmute_copy` rely on the compiler's SIMD layout guarantees and explicit size checks. `SimdElement` must not be implemented for types where arbitrary bit patterns are invalid. Mask conversion deliberately manufactures all-one bit patterns through byte initialization, so any future lane type added to `SimdM` must still satisfy the all-bit-patterns-valid invariant. `extract_dyn` is marked for testing because dynamic lane extraction may compile poorly on many targets.

## Test and Build Signals

The file itself has no local test module, but it is structured to support tests in architecture modules through `PartialEq`, `Debug`, `ZERO`, `splat`, and array access. Build-time signals include use of unstable rustc attributes, `#[repr(simd)]`, manual `Clone` implementations to avoid a known derive ICE, and const-evaluable helper functions. Failures are likely to appear as compiler errors in SIMD layout/intrinsic use, const-eval restrictions, or downstream intrinsic tests that compare vector results.
