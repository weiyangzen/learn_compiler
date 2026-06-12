# Research: sources/rust/src/tools/clippy/clippy_lints/src/zero_repeat_side_effects.rs

## Purpose
This file implements `ZERO_REPEAT_SIDE_EFFECTS`, a suspicious lint for zero-length array or `vec!` repeat initializers whose repeated expression still has side effects.

## Important APIs/Data Structures
- `ZeroRepeatSideEffects` is a late lint pass.
- `inner_check` performs side-effect detection and diagnostic construction.
- `let_stmt_suggestion` and `assign_expr_suggestion` format context-sensitive manual suggestions.

## Control Flow
`check_expr` detects `vec![expr; 0]` and `[expr; 0]` only when the repeat count is a literal zero, not a constant path. `inner_check` requires `inner_expr.can_have_side_effects()`, determines the parent context, computes the result type, and suggests evaluating the side effect separately followed by an empty vector/array cast. It handles let statements, assignment desugaring, direct assignments, statement contexts, and expression contexts with braces.

## Dependencies
It uses Clippy vector macro parsing, snippets/indentation, diagnostics, rustc HIR const args, literal kinds, parent nodes, local source metadata, type suggestability, and never-type feature checks.

## Integration Points
The lint integrates with HIR parent context to produce useful suggestions while avoiding semicolon/span corruption. It uses type information to cast empty initializers to the original result type.

## Risks
Suggestions are intentionally `Unspecified` applicability because moving side effects can change evaluation order or readability. Literal-zero-only detection avoids cfg-dependent constant false positives but misses some real cases.

## Test/Build Signals
Tests should cover arrays and vecs, function calls and non-side-effect expressions, literal zero versus constants, let/assignment/statement/expression contexts, never types, indentation, and assignment desugaring. Build signals include HIR const arg or parent node changes.
