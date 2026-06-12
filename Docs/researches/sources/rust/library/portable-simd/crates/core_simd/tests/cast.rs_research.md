# Research: sources/rust/library/portable-simd/crates/core_simd/tests/cast.rs

## Purpose
Property-tests selected SIMD lane casts against Rust scalar `as` casts across float, signed, unsigned, and pointer-sized integer families.

## Important APIs/Data Structures
Defines `cast_types!`, which creates nested modules for each source and target scalar type. Each generated test uses `Simd<$start, N>::cast::<$target>` and compares it with `x as $target` through `test_helpers::test_unary_elementwise`.

## Control Flow
Macro invocations enumerate source-to-target conversions. For each pair, `test_lanes!` expands one const-generic cast test over the lane matrix and property-generates arrays of source values.

## Dependencies
Depends on `core_simd::simd`, `#![feature(portable_simd)]`, and, for broad lane coverage, the local `test_helpers` crate. Some tests add `wasm_bindgen_test` attributes for browser execution on `wasm32`. It relies on `core_simd::simd::prelude::*` for `Simd` and cast traits.

## Integration Points
Validates the generic `Simd::cast` conversion layer used by numeric SIMD code and by tests that reinterpret or narrow lane values.

## Risks
The file intentionally focuses on conversions likely to expose narrowing, sign, and float behavior; widening conversions are noted as less interesting and not exhaustively listed. Scalar `as` semantics include saturation/rounding details for float-to-int casts, so backend SIMD casts must track Rust semantics closely.

## Test/Build Signals
Failures point to cast lowering mismatches for a specific source/target pair and lane count. Passing means selected conversion matrices agree with scalar `as` for generated values.
