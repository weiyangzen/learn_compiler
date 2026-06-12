# Research: sources/rust/library/portable-simd/crates/core_simd/src/ops/shift_scalar.rs

## Purpose
This submodule adds shift operators where the right-hand side is a scalar integer rather than another SIMD vector.

## Important APIs/Data Structures
The `impl_splatted_shifts!` macro implements `Shl` and `Shr` for `Simd<T, N>` and `&Simd<T, N>` with scalar or borrowed scalar RHS. It covers signed, unsigned, and pointer-sized integer types.

## Control Flow
Each scalar shift RHS is converted into `Simd::splat(rhs)` and delegated to the vector shift operator.

## Dependencies
It depends on `crate::simd::Simd` and the base shift implementations in `ops.rs`.

## Integration Points
Signed integer numeric methods use vector shifts, and user code can write idiomatic `vector << scalar` or `vector >> scalar` operations.

## Risks
Scalar RHS types are enumerated to avoid inference issues, so new integer-like element types require explicit updates. Shift semantics still rely on the base operator's wrapping of oversized shifts.

## Test/Build Signals
Tests for `Simd<i32, N> << 3`, borrowed variants, and oversized scalar shifts validate this module.
