# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/mul.rs

## Purpose
This module implements soft-float multiplication for f16, f32, f64, and f128.

## Important APIs/Data Structures
The core helper is `mul<F: Float>`. Exported symbols include `__mulhf3`, `__mulsf3`, `__muldf3`, and `__multf3` with `__mulkf3` PowerPC alias.

## Control Flow
The function handles NaNs, infinities, zero products, and denormal normalization first. It sets implicit bits, performs widened significand multiplication, computes the biased product exponent with denormal scale adjustments, normalizes the product high/low halves, handles overflow or denormal underflow, applies the result sign, and rounds to nearest-even from the low half.

## Dependencies
It depends on `crate::support::{CastInto, DInt, Float, HInt, Int, MinInt}` and intrinsic alias attributes.

## Integration Points
Compiler-emitted multiplication libcalls use these symbols when hardware operations are unavailable. `builtins-test/tests/mul.rs` validates exact representation behavior for enabled types.

## Risks
Widened multiplication and low-half sticky handling are width-sensitive. Infinity times zero must produce NaN, and denormal scaling must preserve correct rounding.

## Test/Build Signals
Float multiplication fuzz tests compare against native/apfloat results; CI cfg exclusions document known ARM/native support limitations.
