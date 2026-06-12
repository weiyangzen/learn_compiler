# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/pow.rs

## Purpose
This module implements float-to-signed-integer power intrinsics.

## Important APIs/Data Structures
The generic helper `pow<F: Float>(a, b)` uses exponentiation by squaring. Exported symbols are `__powisf2`, `__powidf2`, and `__powitf2` with PowerPC alias `__powikf2`.

## Control Flow
The function records whether the exponent is negative, converts its magnitude with `Int::abs_diff`, accumulates a multiplier when the current exponent bit is set, squares the base each iteration, shifts the exponent down, and returns either the product or its reciprocal.

## Dependencies
It depends on `crate::support::{Float, Int}` and the float type’s `Mul`/`Div` operations.

## Integration Points
`builtins-test/tests/float_pow.rs` fuzzes these intrinsics against native `powi` with tolerances. Compiler codegen can lower power-by-integer helpers to these symbols.

## Risks
Because it uses the host float operations internally, behavior inherits target arithmetic quirks. Negative exponent handling depends on reciprocal division and can amplify rounding differences.

## Test/Build Signals
Pow tests run only where system operations are available and accept type-specific tolerances rather than exact representation.
