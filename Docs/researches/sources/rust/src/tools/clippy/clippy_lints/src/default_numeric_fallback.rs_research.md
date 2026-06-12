# Research: sources/rust/src/tools/clippy/clippy_lints/src/default_numeric_fallback.rs

## Purpose
This module implements `DEFAULT_NUMERIC_FALLBACK`, a restriction lint that warns when unsuffixed numeric literals appear unconstrained and may fall back to `i32` or `f64` during type inference.

## Important APIs/Data Structures
`DefaultNumericFallback` is a late lint pass that visits each body with `NumericFallbackVisitor`. The visitor maintains `ty_bounds: Vec<ExplicitTyBound>`, a stack indicating whether the current expression context has an explicit numeric type bound.

## Control Flow
`check_body` seeds the visitor based on whether the body belongs to a non-inline const/static context. The visitor pushes bounds for function arguments, method receivers, struct fields, let statements with explicit types, and certain return contexts. `check_lit` emits only for unsuffixed integer or float literals whose inferred type is exactly fallback `i32` or `f64` and whose current bound is not explicit.

## Dependencies
The implementation uses rustc HIR visitation, typeck results, function signatures, const context queries, literal kind information, and `clippy_utils::numeric_literal::format` for suffix-preserving suggestions.

## Integration Points
This lint is independent from rustc's actual inference algorithm and integrates as a late body visitor. It uses HIR IDs for diagnostics so pattern literals and expression literals can both be linted.

## Risks
The module documents known false positives and false negatives because its bound stack approximates inference. Macro literals, return expressions, function pointer signatures, struct update bases, and generic numeric contexts can be hard to model precisely.

## Test/Build Signals
Tests should cover unconstrained literals, explicit variable types, function/method argument constraints, struct field constraints, pattern literals, const/static contexts, inline consts, macro inputs, and suffix formatting for decimal, float, and separated literals.
