# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/ln1p.rs

## Purpose
Detects `(1.0 + x).ln()` or `(x + 1.0).ln()` and suggests `x.ln_1p()` under `IMPRECISE_FLOPS`.

## Important APIs/Data Structures
The file exposes `pub(super) fn check`, using `ConstEvalCtxt` to identify a `1.0` addend and `prepare_receiver_sugg` to produce a valid receiver expression.

## Control Flow
`check` inspects the receiver of an `ln` method call. If the receiver is an addition and exactly one side evaluates to one as `f32` or `f64`, the other side becomes the receiver in a `.ln_1p()` suggestion.

## Dependencies
Uses Clippy diagnostics, rustc HIR binary expressions, constant evaluation, `Applicability`, and the shared `IMPRECISE_FLOPS` lint.

## Integration Points
Called by the floating-point dispatcher for floating-point `.ln()` method calls in std contexts outside const contexts.

## Risks
Only exact addition with literal/constant one is handled; broader `(x + y).ln()` transformations are intentionally left as TODO because they need arithmetic adjustment.

## Test/Build Signals
Tests should cover one on left and right, `f32`/`f64`, nested expressions, non-one constants, non-addition receivers, and unsuffixed literal receiver suggestion handling.
