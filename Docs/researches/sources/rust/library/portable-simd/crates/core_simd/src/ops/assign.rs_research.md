# Research: sources/rust/library/portable-simd/crates/core_simd/src/ops/assign.rs

## Purpose
This submodule implements assignment forms of SIMD arithmetic, bitwise, division, remainder, and shift operators.

## Important APIs/Data Structures
The `assign_ops!` macro implements `AddAssign`, `MulAssign`, `SubAssign`, `DivAssign`, `RemAssign`, `BitAndAssign`, `BitOrAssign`, `BitXorAssign`, `ShlAssign`, and `ShrAssign` for `Simd<T, N>` with generic RHS types where the corresponding non-assignment operator returns `Self`.

## Control Flow
Each assignment method replaces `*self` with `self.<operator>(rhs)`. This delegates all semantic checks, panics, and intrinsic behavior to the base operator implementations in `ops.rs`.

## Dependencies
It depends on items imported by `super::*`, especially `Simd`, `SimdElement`, and the core operator traits.

## Integration Points
Assignment operators are used by examples such as dot product accumulation and n-body velocity/position updates. They provide idiomatic Rust mutation syntax over SIMD vectors.

## Risks
Because assignment delegates to base operators, any base operator panic or wrapping behavior is preserved. Generic RHS support must remain aligned with implemented base operator combinations.

## Test/Build Signals
Examples using `+=`, `-=`, and similar operators plus operator trait tests validate this file.
