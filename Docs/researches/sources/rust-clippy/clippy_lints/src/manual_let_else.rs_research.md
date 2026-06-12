# Research: sources/rust-clippy/clippy_lints/src/manual_let_else.rs

## Purpose
Provides `MANUAL_LET_ELSE`, implemented as helper logic on `QuestionMark`, to detect `let x = if let ... { ... } else { diverge }` or similar `match` patterns that can become `let ... else`.

## Important APIs/Data Structures
The central entry point is `QuestionMark::check_manual_let_else`. Helpers include `is_arms_disjointed`, `is_enum_variant`, `emit_manual_let_else`, `replace_in_pattern`, `pat_allowed_for_else`, and `expr_simple_identity_map`. `FxHashMap<Symbol, (&Pat, BindingMode)>` maps inner bindings to target outer patterns.

## Control Flow
The checker only examines `let` statements with initializer, no type, no existing `else`, matching syntax context, and MSRV support. For `if let`, it requires the then branch to be an identity mapping and else branch to diverge. For `match`, it requires two unguarded arms, a diverging eligible arm, optional disjointness checks, and identity mapping in the non-diverging arm. Emission constructs a `let PAT = EXPR else BODY;` suggestion, rewriting nested patterns where possible.

## Dependencies
Uses `IfLetOrMatch`, `MatchLintBehaviour`, question-mark lint coordination, never-expression detection, pattern walking, HIR resolution, snippets, and MSRV `LET_ELSE`.

## Integration Points
Not a standalone pass; it is called from the `QuestionMark` lint machinery. It avoids overlapping with `QUESTION_MARK` when that lint is allowed and more appropriate.

## Risks
Pattern rewriting is explicitly imperfect and uses `HasPlaceholders` in complex cases. Binding collisions, nested replacements, and match-arm coverage are conservative.

## Test/Build Signals
Tests should cover if-let and match forms, question-mark overlap, enum disjointness, binding modes, pattern replacement shapes, diverging branches, MSRV, and match-lint behavior settings.
