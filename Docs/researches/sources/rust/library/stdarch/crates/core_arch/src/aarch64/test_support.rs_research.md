# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/test_support.rs

## Purpose

This file provides helper data generators and comparison harnesses for AArch64 NEON-oriented tests, especially 64-bit floating-point and polynomial comparison intrinsics. It abstracts repeated vector filling, bit-casting, and expected-value comparison so individual intrinsic tests can focus on the intrinsic and scalar reference function.

## Important APIs/Data Structures

- `V_u64!()` and `V_f64!()` macros generate representative test inputs, including bit patterns, infinities, and `NaN`.
- `to64!($t)` and `to128!($t)` macros generate transmute-based casts from vector types to integer bit patterns for comparison.
- `test<T, U, V, W, X>(...)` is the generic comparison engine. It fills vector operands, runs the tested intrinsic, builds the expected vector, casts both to comparable bit patterns, and asserts equality with diagnostic context.
- `gen_fill_fn!` creates lane-splat helpers such as `fill_u64`, `fillq_u64`, `fill_f64`, `fillq_f64`, `fill_p64`, and `fillq_p64`.
- `gen_test_fn!` creates typed harness entry points such as `test_ari_f64`, `test_cmp_f64`, `testq_ari_f64`, `testq_cmp_f64`, `test_cmp_p64`, and `testq_cmp_p64`.

## Control Flow

Generated test harness functions call the generic `test` function with a value set, fill functions, a bit-cast function, the intrinsic under test, and a scalar verifier. The generic function zips the input vector with itself, creates two vector operands for each pair, computes actual and expected outputs, casts them to integer representations, and uses `assert_eq!` for validation.

## Dependencies

The file imports AArch64 NEON types from `crate::core_arch::aarch64::neon::*`, shared ARM types from `arm_shared::*`, and SIMD vector types from `simd::*`. It uses `std::mem::transmute` for representation casts and `Vec` for input construction.

## Integration Points

This is test-only support for architecture tests that need compact wrappers around repeated NEON comparison patterns. The generated fill and test functions are `pub(crate)`, allowing sibling tests in the crate to reuse them without making them part of the public architecture API.

## Risks

- The helpers rely heavily on `transmute`, so type sizes and lane layouts must remain exactly aligned with the NEON type aliases.
- `V_f64!()` includes `NaN`; arithmetic tests comparing raw bit patterns must be intentional about expected `NaN` representations.
- The pair generation uses `vals.iter().zip(vals.iter())`, which tests same-index pairs only, not the full Cartesian product.

## Test/Build Signals

There are no local `#[test]` functions in this support file. Its signal comes from downstream tests that call the generated `test_*` helpers; compilation validates the vector type layouts used by the transmutes.
