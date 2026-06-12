# Research: sources/rust-clippy/clippy_lints/src/matches/redundant_guards.rs

## Purpose
Finds match guards that can be folded into the arm pattern itself, such as `Some(x) if x == 2` becoming `Some(2)`. This improves readability and reduces redundant local binding checks.

## Important APIs/Data Structures
The entry point is `check`. Supporting items include `PatBindingInfo`, `get_pat_binding`, `check_method_calls`, `emit_redundant_guards`, and `expr_can_be_pat`. It uses HIR `Arm`, `ExprKind`, `PatKind`, binary operators, let guards, and method call guards.

## Control Flow
For each guarded arm, the module detects guards that inspect a local bound by the arm pattern. It handles nested match/let guard forms, equality/inequality checks, and selected method calls when MSRV allows pattern equivalents. It then emits multipart suggestions replacing the binding with a narrower pattern and removing the guard.

## Dependencies
Uses `clippy_utils` diagnostics, MSRV handling, path/method helpers, pattern visitors, and source snippets. Rustc HIR/type APIs resolve locals and validate pattern-eligible expressions.

## Integration Points
Called by `matches/mod.rs` under `REDUNDANT_GUARDS`. It interacts with MSRV settings stored in the `Matches` pass.

## Risks
Incorrectly converting expressions into patterns can change evaluation or matching semantics. Multi-binding patterns are rejected to avoid ambiguous substitutions.

## Test/Build Signals
Tests should cover equality guards, let guards, nested match guards, method guards, by-reference bindings, multiple bindings, MSRV gates, expressions not valid as patterns, and macro/comment spans.
