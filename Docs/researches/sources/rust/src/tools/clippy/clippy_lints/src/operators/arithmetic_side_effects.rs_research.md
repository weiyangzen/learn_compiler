# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/arithmetic_side_effects.rs

## Purpose
Implements the `ARITHMETIC_SIDE_EFFECTS` lint for arithmetic that can overflow, panic, or otherwise have surprising side effects outside configured safe cases.

## Important APIs/data structures
`ArithmeticSideEffects` stores configured allowed unary and binary type sets, a `const_span` suppression range, disallowed integer method names, and `expr_span` to avoid duplicate reports. Helper functions classify integers, `NonZero` unsigned types, literals, primitive conversions, and operations safe due to smaller source types.

## Control flow
`check_expr` dispatches binary ops, assign ops, arithmetic method calls, and unary negation. `manage_bin_ops` suppresses const-evaluable operations, unsupported operators, configured allowed types, safe `NonZero` division/remainder, literal no-ops, safe small-source additions/multiplications, and constant literal pairs before linting. Method calls map `add`, `div`, etc. to operator checks and additionally flag risky wrapping/saturating division or remainder by non-literal-zero. Body hooks suppress const/static bodies.

## Dependencies
Uses Clippy config, rustc HIR operators and method calls, constant evaluation, typeck adjusted types, proc-macro filtering, lint allow checks, and diagnostic symbols.

## Integration points
Runs as a late lint pass in the operators lint family and respects user configuration for allowed arithmetic types.

## Risks
Safety classification is intentionally conservative and type-string based for configured allowances. Const span tracking and duplicate suppression must be correct to avoid noisy diagnostics.

## Test/build signals
Tests should cover each arithmetic operator, assignment operators, integer methods, const/static contexts, configured allowed types, `NonZero` RHS, literal identities, smaller-source conversions, unary negation, proc macros, and duplicate suppression.
