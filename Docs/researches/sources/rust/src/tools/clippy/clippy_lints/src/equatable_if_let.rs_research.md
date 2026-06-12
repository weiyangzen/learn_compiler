# Research: sources/rust/src/tools/clippy/clippy_lints/src/equatable_if_let.rs

## Purpose
Implements `EQUATABLE_IF_LET`, a nursery lint for `if let` pattern checks that can be expressed as equality or `matches!`, reducing binding surprises and improving boolean composition.

## Important APIs/Data Structures
`PatternEquality` is a `LateLintPass`. Helpers include `is_unary_pattern`, `is_structural_partial_eq`, and `contains_type_mismatch`. The code inspects `ExprKind::Let`, `PatKind`, pattern adjustments, and expression/pattern types.

## Control Flow
`check_expr` targets non-macro let expressions with unary patterns. If the initializer type implements `PartialEq` against the pattern type, no pattern/reference mismatch exists, and the context is not const, it suggests `expr == pattern`. Otherwise it suggests `matches!(expr, pattern)`.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, `implements_trait`, const-context detection, HIR patterns, and rustc typeck pattern adjustment data.

## Integration Points
Runs on HIR expressions after type checking. It emits machine-applicable snippets when source extraction is reliable, wrapping struct patterns for equality syntax.

## Risks
Equality can be invalid in const contexts and for adjusted reference patterns. The fallback to `matches!` preserves pattern semantics but may be less direct than equality.

## Test/Build Signals
Tests should cover literals, tuple/struct patterns, OR/binding/wildcard exclusions, reference mismatches, const contexts, macro-generated patterns, and types without compatible `PartialEq`.
