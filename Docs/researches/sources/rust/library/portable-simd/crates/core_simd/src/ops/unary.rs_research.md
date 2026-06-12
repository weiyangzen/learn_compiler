# Research: sources/rust/library/portable-simd/crates/core_simd/src/ops/unary.rs

## Purpose
This submodule implements unary negation and bitwise not for SIMD vectors.

## Important APIs/Data Structures
The `neg!` macro implements `Neg` for `f16`, `f32`, `f64`, and signed integer SIMD vectors using `simd_neg`. The `not!` macro implements `Not` for signed and unsigned integer SIMD vectors by XORing with an all-ones splat.

## Control Flow
Negation calls the SIMD intrinsic directly. Bitwise not constructs an all-ones vector for the scalar type and uses the existing XOR operator.

## Dependencies
It depends on `Simd`, `SimdElement`, `core::ops::{Neg, Not}`, SIMD intrinsics, and bitwise XOR support from `ops.rs`.

## Integration Points
Unary operators are used by signed and unsigned numeric traits, mask-adjacent bit logic, and user code.

## Risks
Negation is only valid for signed integers and floats, while bitwise not is only implemented for integers. Incorrectly extending these macros would expose invalid operations.

## Test/Build Signals
Unary operator tests across scalar types, unsigned wrapping-neg implementations, and numeric trait tests cover this behavior.
