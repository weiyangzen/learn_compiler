# Research: sources/rust-clippy/clippy_lints/src/operators/numeric_arithmetic.rs

## Purpose
Implements stateful detection for floating-point arithmetic, excluding comparisons, boolean operators, constants, and nested duplicate reports.

## Important APIs/Data Structures
The central type is `Context`, with `expr_id` for suppressing nested expressions and `const_span` for constant contexts. Public methods are `check_binary`, `check_negate`, `expr_post`, `enter_body`, and `body_post`.

## Control Flow
Binary arithmetic checks skip already-reported or constant spans, ignore non-arithmetic operators, then lint when both operands are floating point. Unary negation is linted for non-constant floating values. Body hooks track const and static bodies.

## Dependencies
Uses `ConstEvalCtxt`, `LateContext`, HIR body owner kinds, spans, and `FLOAT_ARITHMETIC`.

## Integration Points
Owned by `Operators` as `arithmetic_context` and called from expression and body hooks.

## Risks
State reset must align with HIR traversal. Incorrect `const_span` handling can either miss lints or report inside constants.

## Test/Build Signals
Tests should cover nested float arithmetic, unary negation, constants/statics, comparisons exclusion, and body enter/exit behavior.
