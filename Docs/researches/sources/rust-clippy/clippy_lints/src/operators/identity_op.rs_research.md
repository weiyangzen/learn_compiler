# Research: sources/rust-clippy/clippy_lints/src/operators/identity_op.rs

## Purpose
Detects arithmetic and bitwise identity operations, such as `x + 0`, `x * 1`, `x & -1`, shifts by zero, and redundant remainders.

## Important APIs/Data Structures
Primary entry point is `check`. Supporting pieces include `Parens`, `needs_parenthesis`, `is_allowed`, `check_remainder`, `is_redundant_op`, `span_ineffective_operation`, and associated-function guards.

## Control Flow
The lint first verifies integral operands and excludes ambiguous associated `Self` constructors. It evaluates candidate identity constants, peels references, checks reference erasure, determines whether the replacement needs parentheses, and emits a reduced-expression suggestion.

## Dependencies
Uses `ConstEvalCtxt`, `FullInt`, integer clipping helpers, `get_expr_use_site`, HIR parent traversal, type information, snippets, and rustc syntax contexts.

## Integration Points
Called for non-expanded binary expressions by `operators/mod.rs` and emits `IDENTITY_OP`.

## Risks
Suggestion correctness is sensitive to precedence, statement-vs-expression parsing, erased references, and type inference from associated functions.

## Test/Build Signals
Tests should cover each identity operator, signed `-1`, reference coercions, if/match/block replacement parentheses, associated constructors, typed lets, and function returns.
