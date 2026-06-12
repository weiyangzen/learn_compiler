# Research: sources/rust-clippy/clippy_lints/src/default_numeric_fallback.rs

## Purpose
This file implements `DEFAULT_NUMERIC_FALLBACK`, a restriction lint that reports unsuffixed numeric literals that may fall back to `i32` or `f64` because no explicit numeric type bound was found.

## Important APIs and Data Structures
- `DefaultNumericFallback` is a stateless late lint pass.
- `NumericFallbackVisitor` walks body HIR while maintaining `ty_bounds: Vec<ExplicitTyBound>`.
- `ExplicitTyBound(bool)` records whether the current expression position has an explicit numeric type bound.
- `check_lit` emits suffix suggestions for fallback literals.
- `fn_sig_opt` retrieves function signatures without triggering unwanted inference substitution behavior.

## Control Flow
`check_body` initializes the visitor with a parent const/static bound state. The visitor pushes explicit numeric bounds for let type annotations, function and method arguments, struct fields, and explicit function return blocks. It visits literals and pattern literals, and when the current bound is not explicit, the literal is unsuffixed, not from an external macro, and its inferred type is `i32` or `f64`, it suggests adding the corresponding suffix. Return expressions and explicitly typed return blocks are skipped because their types are constrained.

## Dependencies
The file uses Clippy numeric literal formatting, snippet extraction, diagnostics, and lint context access. Rustc dependencies include HIR visitor traits, bodies, blocks, const context, expressions, function signatures, patterns, statements, struct update syntax, literal kinds, and middle type APIs.

## Integration Points
This standalone late lint pass runs per body. It uses rustc's inferred final literal types but applies its own bound-tracking algorithm rather than querying the full inference reason.

## Risks
The file documents known false positives and false negatives because the algorithm is independent of rustc inference. Complex generic constraints, macro-expanded literals, closure contexts, and inferred struct bases can be misclassified. Const/static contexts are treated as explicitly bound except inline consts, which support inference.

## Test and Build Signals
Tests should cover let annotations, function arguments, method receivers, struct fields, return expressions, pattern literals, const/static bodies, inline const, external macros, integer and float suffix formatting, and generic functions. Build signals include HIR visitor API changes and type signature representation changes.
