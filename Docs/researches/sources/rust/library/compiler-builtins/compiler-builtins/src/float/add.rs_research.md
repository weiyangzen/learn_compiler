# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/add.rs

## Purpose
This module implements soft-float addition for f16, f32, f64, and f128, with ABI aliases for ARM and PowerPC.

## Important APIs/Data Structures
The core helper is generic `add<F: Float>`. Exported symbols include `__addhf3`, `__addsf3`, `__adddf3`, and `__addtf3` with `__addkf3` PowerPC alias.

## Control Flow
The algorithm handles zeros, infinities, NaNs, and opposite infinities first. It orders operands by absolute value, extracts exponent/significand fields, normalizes denormals, aligns the smaller significand with sticky bits, performs add or subtract based on signs, normalizes the result, handles overflow/denormal output, and rounds using round/guard/sticky bits with ties to even.

## Dependencies
It depends on `crate::support::{CastFrom, CastInto, Float, Int, MinInt}` and intrinsic attribute macros.

## Integration Points
`sub.rs` implements subtraction by toggling the second operand sign and calling these add symbols. `builtins-test/tests/addsub.rs` validates exact representation behavior against apfloat/native operations.

## Risks
Correct signed-zero handling, NaN quieting, cancellation normalization, sticky-bit alignment, and final rounding are all subtle. Any type-trait bound change can affect f128 or no-std portability.

## Test/Build Signals
`addsub.rs` fuzzes float pairs under cfg-enabled types. CI also checks aliases and symbol duplication through `symbol-check`.
