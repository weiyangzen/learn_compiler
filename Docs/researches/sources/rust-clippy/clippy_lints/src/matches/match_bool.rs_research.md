# Research: sources/rust-clippy/clippy_lints/src/matches/match_bool.rs

## Purpose
Flags `match` expressions over booleans that are clearer as `if`/`else` expressions. It targets two-arm boolean matches, including guarded true/false branches where a direct conditional can represent the same logic.

## Important APIs/Data Structures
The entry point is `check`. It uses HIR `Expr`, `Arm`, `PatKind`, `PatExprKind`, and `LitKind`, plus snippet helpers and `is_unit_expr` to shape suggestions for statement-like branch bodies.

## Control Flow
The lint confirms the scrutinee type is `bool`, validates the arms are boolean literal patterns, builds a condition from the first arm and optional guard, identifies true and false branch bodies, then formats an `if`/`else` replacement. Unit branch bodies may produce abbreviated suggestions.

## Dependencies
Uses `clippy_utils` diagnostics and source snippets. Rustc HIR and typeck results provide boolean typing, literal extraction, guards, and spans.

## Integration Points
Dispatched from the `Matches` late lint pass in `matches/mod.rs` under `MATCH_BOOL`. It is one of the early match-form simplifiers for ordinary match expressions.

## Risks
Guard handling and arm order can invert logic if not handled carefully. Formatting branch bodies from snippets can be fragile around macros, comments, and unit expressions.

## Test/Build Signals
Tests should include `true` first, `false` first, guarded arms, unit bodies, expression bodies, comments, and macro-generated matches. Build signals are rustc HIR literal and guard API stability.
