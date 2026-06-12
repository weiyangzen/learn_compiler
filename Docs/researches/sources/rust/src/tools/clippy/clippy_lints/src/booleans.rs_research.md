# Research: sources/rust/src/tools/clippy/clippy_lints/src/booleans.rs

## Purpose
This file implements `NONMINIMAL_BOOL` and `OVERLY_COMPLEX_BOOL_EXPR`, simplifying boolean expressions and flagging likely logic bugs in overly complex expressions.

## Important APIs/Data Structures
`NonminimalBool` stores `Msrv`. `METHODS_WITH_NEGATION` maps methods such as `is_some`/`is_none` and `is_some_and`/`is_none_or`. `NonminimalBoolVisitor`, `Hir2Qmm`, `SuggestContext`, and `Stats` convert HIR boolean expressions into `quine_mc_cluskey::Bool`, simplify them, and generate suggestions.

## Control Flow
The late pass visits each function body and separately checks equality/inequality involving inverted operands. The visitor processes boolean `&&`, `||`, and `!` expressions, converts them to QMC form, limits complexity, compares terminal/operation statistics, emits logic-bug diagnostics when a terminal can be optimized away, or emits simplification suggestions. `simplify_not` handles comparisons, negatable Option/Result methods, closures, and double negation.

## Dependencies
It depends on `clippy_config`, Clippy diagnostics, HIR visitors, MSRV helpers, expression equivalence, suggestions, type trait checks, source snippets, `quine_mc_cluskey`, rustc HIR/type APIs, spans, symbols, and formatting.

## Integration Points
This lint is a central late HIR boolean simplification pass and coordinates with MSRV for newer negated methods. It respects lint levels to avoid emitting `NONMINIMAL_BOOL` when allowed off.

## Risks
Boolean minimization can produce correct but less readable suggestions, so applicability is often unspecified. QMC has exponential behavior, mitigated by operation limits. Expression equivalence and source snippet recovery control correctness and coverage.

## Test/Build Signals
Tests should cover De Morgan simplifications, double negation, comparison inversion, Option/Result negated methods, closures, complex expression limits, overly complex bug reports, macro expansions, and lint-level suppression.
