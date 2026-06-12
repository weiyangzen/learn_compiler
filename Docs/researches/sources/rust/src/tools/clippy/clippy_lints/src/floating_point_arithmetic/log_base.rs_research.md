# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/log_base.rs

## Purpose
Detects `x.log(2.0)`, `x.log(10.0)`, and `x.log(E)` and suggests specialized `log2`, `log10`, or `ln` methods under `SUBOPTIMAL_FLOPS`.

## Important APIs/Data Structures
`get_specialized_log_method` maps constant base expressions to method names. `check` emits the corresponding suggestion.

## Control Flow
The helper evaluates the log base in the expression syntax context. It compares the constant against `2`, `10`, and `E` for both `f32` and `f64`. If matched, `check` uses the original receiver snippet and produces `<receiver>.<method>()`.

## Dependencies
Uses `ConstEvalCtxt`, `Sugg`, rustc HIR expressions, standard float constants, and the shared lint.

## Integration Points
Called by the dispatcher for floating-point `.log(...)` method calls when std floating-point methods are available.

## Risks
Floating constant comparison is exact to the evaluated constants. Approximate values near `E`, `2`, or `10` are not transformed.

## Test/Build Signals
Tests should cover each specialized base, `f32` and `f64` constants, nonconstant bases, nonmatching bases, receiver snippets requiring parentheses, and no-std/const dispatcher suppression.
