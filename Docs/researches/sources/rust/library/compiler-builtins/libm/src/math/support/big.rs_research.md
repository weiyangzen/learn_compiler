# Research: sources/rust/library/compiler-builtins/libm/src/math/support/big.rs

## Purpose
Defines 256-bit integer support types used for wide arithmetic beyond native `u128`.

## Important APIs/Data Structures
Types are `u256 { hi: u128, lo: u128 }` and `i256 { hi: i128, lo: u128 }`. They implement `MinInt`, `HInt`, `DInt`, formatting traits, and common bit/add/sub/shift operations via `impl_common!`.

## Control Flow
The code provides conversions between signed and unsigned views, widening from 128-bit halves, zero-widening multiplication using 64-bit limb products, signed widening helpers, and high/low half extraction.

## Dependencies
Uses `core::{fmt, ops}` and local support traits `DInt`, `HInt`, `Int`, and `MinInt`.

## Integration Points
Part of `math::support`; used by generic arithmetic where double-width integer operations are needed.

## Risks
Debug assertions catch overflow and invalid shifts, but release behavior relies on callers satisfying trait contracts. Signed `i128::widen_mul` is intentionally unimplemented.

## Test/Build Signals
Has a sibling `tests` module. Formatting is unimplemented under `compiler-builtins` feature.
