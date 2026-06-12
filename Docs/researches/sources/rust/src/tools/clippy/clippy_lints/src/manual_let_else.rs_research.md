# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_let_else.rs

## Purpose
Finds `let` initializers that manually express `let...else` using `if let` or two-arm `match`, then suggests a `let PAT = EXPR else { ... };` form.

## Important APIs/Data Structures
The lint `MANUAL_LET_ELSE` is exposed through `QuestionMark::check_manual_let_else`. Important helpers are `expr_simple_identity_map`, `replace_in_pattern`, `pat_allowed_for_else`, `is_arms_disjointed`, and `is_enum_variant`. The code uses `FxHashMap<Symbol, (&Pat, BindingMode)>` to map inner bindings to outer local subpatterns.

## Control Flow
The entry point inspects `let` statements without explicit type or existing `else`. For `if let`, the then branch must simply return the matched binding(s), and the else branch must diverge. For `match`, there must be two unguarded arms, one diverging and one identity arm. The suggestion rewrites the matched pattern by substituting outer binding names and preserves else-body block formatting.

## Dependencies
Depends on `IfLetOrMatch`, HIR pattern walking, `is_never_expr`, question-mark lint coordination, `MatchLintBehaviour`, MSRV `LET_ELSE`, source snippets, and Rust pattern APIs.

## Integration Points
This file is part of the `question_mark` lint implementation, not a standalone pass. It suppresses itself when `QUESTION_MARK` should handle the same shape and respects match lint behavior configuration.

## Risks
Pattern rewriting is complex and intentionally not fully machine-applicable. It may miss patterns with renames, repeated bindings, collisions, guards, non-well-known enum variants, or bodies that are not simple identity expressions.

## Test/Build Signals
Tests should cover `if let`, `match`, enum variant disjointness, Option/Result type policy, question-mark interactions, pattern substitution for structs/tuples/or-patterns, block wrapping after trailing `}`, and MSRV behavior.
