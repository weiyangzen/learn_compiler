# Research: sources/rust-clippy/clippy_lints/src/blocks_in_conditions.rs

## Purpose

`blocks_in_conditions.rs` implements `BLOCKS_IN_CONDITIONS`, discouraging braced blocks or complex blocks directly in `if` conditions and normal `match` scrutinees.

## Important APIs/Data Structures

The lint pass is `BlocksInConditions`. It uses `higher::If::hir` to normalize `if` expressions, rustc `ExprKind::Match` for normal matches, `BlockCheckMode`, `contains_return`, and `snippet_block_with_applicability` for suggestions.

## Control Flow

`check_expr` skips external macros, extracts the condition or scrutinee, and only handles default blocks with matching syntax context. Empty-statement blocks with a tail expression receive a suggestion to remove braces unless the block contains `return`. Blocks with statements receive a suggestion to bind the block result to `let res = ...` before the `if` or `match`.

## Dependencies

Dependencies are Clippy diagnostics and source helpers, higher-level HIR utilities, macro/proc-macro guards, rustc HIR expression types, lint context APIs, and `Applicability`.

## Integration Points

This standalone late lint pass plugs into Clippy's style lint set and operates after HIR lowering, where both if and match conditions are easy to inspect.

## Risks

Risks are source rewriting and control-flow preservation. Conditions containing `return`, proc-macro output, or macro context mismatches are skipped to avoid changing semantics or producing broken snippets.

## Test/Build Signals

Build signals are successful `declare_lint_pass` registration. UI tests should cover single-expression blocks, multi-statement blocks, match scrutinees, macro-produced conditions, proc macros, and conditions containing `return`.
