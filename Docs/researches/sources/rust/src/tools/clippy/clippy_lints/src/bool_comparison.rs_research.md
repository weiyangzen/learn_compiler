# Research: sources/rust/src/tools/clippy/clippy_lints/src/bool_comparison.rs

## Purpose
This file implements `BOOL_COMPARISON`, simplifying boolean comparisons such as `x == true`, `x != false`, and selected boolean order comparisons.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!`. Helpers `check_comparison`, `suggest_bool_comparison`, and `fetch_bool_expr` classify literal and non-literal sides and build `Sugg`-based replacements.

## Control Flow
`check_expr` skips expanded expressions, matches boolean binary operations, avoids `cfg!` expansions, and ensures both sides type-check as bool. It maps each operator to literal-left, literal-right, and no-literal simplification closures, then emits suggestions over the source-callsite span.

## Dependencies
It depends on Clippy diagnostics, suggestions, expansion helpers, block peeling, rustc AST boolean literals, HIR binary operators, spans, and applicability.

## Integration Points
The lint runs as a late pass and relies on type information to distinguish boolean expressions from overloaded or non-bool comparisons.

## Risks
Order comparisons between booleans are unusual and suggestions must preserve operator semantics. Macro expansion and cfg handling are carefully filtered to avoid rewriting generated conditional code.

## Test/Build Signals
Tests should cover equality, inequality, `<`, `>`, literals on either side, no-literal boolean comparisons, cfg macro exclusions, parenthesized/block expressions, and macro expansions.
