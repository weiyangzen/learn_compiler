# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/powf.rs

## Purpose
Detects inefficient or less accurate `powf` uses and suggests `exp`, `exp2`, `sqrt`, `cbrt`, or `powi` as appropriate.

## Important APIs/Data Structures
`get_integer_from_float_constant` converts whole-number float constants to `i32` when the conversion is safe enough to avoid lossy ambiguity. `check` handles both receiver constants and exponent constants.

## Control Flow
If the receiver is constant `E` or `2`, the exponent argument becomes the receiver for `.exp()` or `.exp2()`. If the exponent is `1/2`, `1/3`, or a whole integer in range, it suggests `.sqrt()`, `.cbrt()`, or `.powi(n)`, choosing `SUBOPTIMAL_FLOPS` or `IMPRECISE_FLOPS` accordingly.

## Dependencies
Uses `ConstEvalCtxt`, numeric literal formatting, `Sugg`, standard float constants, and shared lint definitions.

## Integration Points
Called by the dispatcher for floating-point `.powf(...)` calls in std contexts.

## Risks
Constant float equality and integer conversion bounds are conservative. Different methods may have subtly different rounding behavior but are intended to be more accurate or efficient.

## Test/Build Signals
Tests should cover bases `E` and `2`, exponents `0.5`, `1.0/3.0`, integer exponents, out-of-range whole floats, nonconstant exponents, suffix preservation, and lint category selection.
