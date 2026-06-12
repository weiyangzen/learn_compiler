# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/lib.rs

## Purpose
Provides shared suggestion preparation for floating-point arithmetic lints, especially when receiver expressions are unsuffixed float literals.

## Important APIs/Data Structures
`prepare_receiver_sugg` returns a `Sugg` with needed parentheses and, for unsuffixed float literals, an explicit type suffix based on the inferred float type.

## Control Flow
The helper first builds a HIR suggestion. If the expression is unary negation, it inspects the inner literal for suffix purposes. For unsuffixed float literals it appends a missing trailing `0` for forms like `2.`, appends the inferred float type (`f32`, `f64`, etc.), and chooses a parenthesized or non-parenthesized `Sugg` variant that remains syntactically valid.

## Dependencies
Uses `clippy_utils::sugg::Sugg`, rustc AST literal kinds, HIR expression kinds, typeck expression types, and `Applicability`.

## Integration Points
Used by several child modules such as `ln1p`, `mul_add`, and `powf` when constructing method-call suggestions.

## Risks
Literal formatting is syntax-sensitive; incorrect suffix insertion could change parsing or type inference. The helper centralizes this to reduce duplicated bugs.

## Test/Build Signals
Tests should include unsuffixed float literals, negative literals, literals ending with `.`, already-suffixed literals, nonliteral receivers, and receiver expressions needing parentheses.
