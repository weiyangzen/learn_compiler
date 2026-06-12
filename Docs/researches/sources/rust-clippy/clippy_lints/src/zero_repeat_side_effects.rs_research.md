# Research: sources/rust-clippy/clippy_lints/src/zero_repeat_side_effects.rs

## Purpose

`zero_repeat_side_effects.rs` implements the `ZERO_REPEAT_SIDE_EFFECTS` suspicious lint. It warns when `[expr; 0]` or `vec![expr; 0]` contains an expression with side effects, because the expression is still evaluated despite the zero length.

## Important APIs and Data Structures

- `ZeroRepeatSideEffects` is a `LateLintPass`.
- `inner_check()` performs side-effect filtering and diagnostic construction.
- `let_stmt_suggestion()` and `assign_expr_suggestion()` build context-sensitive suggestions.
- It uses `VecArgs::Repeat` to recognize `vec![expr; 0]`.

## Control Flow

`check_expr()` handles zero-length vector repeats and array repeats only when the length syntax is a literal zero, not a named constant. `inner_check()` checks `inner_expr.can_have_side_effects()`, determines parent context, computes the return type, and constructs a suggestion that evaluates the side effect separately before an empty array or vec expression. It emits a verbose suggestion only when the return type is suggestable and never-type constraints allow it.

## Dependencies

The lint depends on Clippy high-level vec parsing, source snippets and indentation helpers, rustc HIR parent nodes, AST integer literals, type suggestability, and side-effect analysis on expressions.

## Integration Points

It runs late so it can inspect types and parent HIR. Its suggestions adapt to let statements, assignment desugarings, expression statements, assignments, and general expression contexts.

## Risks

Side-effect detection is broad and may be conservative. Suggestions are not machine-applicable because preserving formatting, control flow, and type coercions is hard. The lint intentionally ignores constant zero lengths to avoid configuration-dependent false positives.

## Test and Build Signals

Tests should cover array and vec repeats, function calls, harmless literals, literal zero versus const zero, let statements, assignment expressions, expression statements, never-returning side effects, unsuggestable return types, indentation, and macro expansions. Build signals include HIR parent and `VecArgs` API stability.
