# Research: sources/rust-clippy/clippy_lints/src/manual_float_methods.rs

## Purpose
Implements `MANUAL_IS_FINITE` and `MANUAL_IS_INFINITE`, replacing comparisons against positive and negative infinity with float classification methods.

## Important APIs/Data Structures
`Variant` selects the lint and message. `ManualFloatMethods` stores MSRV. `is_not_const` determines whether method availability in const contexts needs an MSRV gate.

## Control Flow
`check_expr` matches binary expressions made of two inner binary comparisons. It partitions the four operands into two local uses and two constants, const-evaluates the constants, verifies they are opposite infinities, and checks both local uses refer to the same local. `== || ==` suggests `.is_infinite()`. `!= && !=` emits multiple finite-related suggestions and notes NaN behavior.

## Dependencies
Uses local-resolution helpers, constant evaluation, diagnostic item/path helpers, proc-macro suppression, MSRV `CONST_FLOAT_CLASSIFY`, and source text extraction.

## Integration Points
Registered as one late pass for two lints. It integrates with Rust constness queries to avoid suggesting non-const methods in const functions before supported MSRV.

## Risks
Operand partitioning is intentionally narrow and focuses on local identifiers. `is_finite` changes NaN behavior relative to `x != inf && x != -inf`, so suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should cover both comparison variants, infinity order reversal, proc-macro suppression, const functions with MSRV, NaN warning suggestions, and non-local expressions.
