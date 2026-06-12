# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/test_support.rs

## Purpose

`test_support.rs` provides reusable helpers for ARM shared intrinsic tests, especially NEON arithmetic, bitwise, and comparison tests. It builds representative scalar value domains, fills vector lanes with scalar values, runs an intrinsic against scalar verifier functions, and compares results after bit-casting vector outputs into integer forms.

## Important APIs and Data Structures

- Value macros `V_u8!`, `V_u16!`, `V_u32!`, `V_u64!`, `V_i8!`, `V_i16!`, `V_i32!`, `V_i64!`, and `V_f32!` provide representative inputs including zero, patterned values, extrema, infinities, and NaN for `f32`.
- `to64!` and `to128!` create closures that transmute vector values to `u64` or `u128` for stable whole-vector comparisons.
- `test<T, U, V, W, X>` is the central generic harness. It fills vectors, calls the intrinsic under test, computes expected vectors with scalar verification logic, casts both to comparable integer shapes, and asserts equality with diagnostic context.
- `gen_fill_fn!` creates lane-splat helper functions such as `fill_u8`, `fillq_s16`, `fill_u64`, and `fillq_f32`.
- `gen_test_fn!` creates typed wrappers such as `test_ari_u8`, `testq_bit_s32`, `test_cmp_s64`, `test_ari_f32`, and `testq_cmp_f32`.

## Control Flow

A generated typed test wrapper receives an intrinsic function and a scalar verifier function. It passes a type-specific value set, fill functions, and cast function into `test`. The generic harness iterates over paired values from the same set, fills vector operands with each scalar, invokes the vector intrinsic, builds the expected vector by applying the verifier to the scalar inputs, bit-casts both outputs, and asserts equality.

The fill helpers create arrays with the same scalar repeated across all lanes, then transmute those arrays through integer comparison shapes into the NEON vector type. This gives tests a concise way to validate lane-uniform behavior across many type widths without manually constructing every vector.

## Dependencies

The file depends on target-specific `arm` or `aarch64` exports, shared NEON vector types, `crate::core_arch::simd::*`, `std::mem::transmute`, and `std::vec::Vec`. It is intended for test builds and uses `std` rather than only `core`.

## Integration Points

`neon/mod.rs` imports this module in its test section and uses the generated wrappers to test many arithmetic, bitwise, and comparison intrinsics. The helpers centralize scalar-domain selection and bitwise comparison logic so individual intrinsic tests can focus on the operation-specific verifier closure.

## Risks

The central `test` function currently uses `vals.iter().zip(vals.iter())`, which pairs each value with itself rather than testing the full Cartesian product of input pairs. That is useful for compact coverage but can miss asymmetric bugs. The harness relies on `transmute` and whole-vector integer comparisons, so vector layout assumptions are part of every test using it. Floating-point NaN comparisons are handled through bit-cast output comparison, but scalar verifier closures must still be chosen carefully for operations with NaN or signed-zero edge cases.

## Test and Build Signals

The main signal is downstream: NEON tests that call `test_ari_*`, `test_bit_*`, and `test_cmp_*` compile and pass. Build failures indicate mismatches between helper signatures and NEON vector types. Runtime assertion diagnostics include the scalar input pair, intrinsic result, and expected result, making lane-uniform semantic regressions easier to localize.
