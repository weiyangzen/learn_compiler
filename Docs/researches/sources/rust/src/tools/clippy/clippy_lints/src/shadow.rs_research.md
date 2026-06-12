# Research: sources/rust/src/tools/clippy/clippy_lints/src/shadow.rs

## Purpose
Implements shadowing restriction lints: `SHADOW_REUSE`, `SHADOW_SAME`, and `SHADOW_UNRELATED`. It classifies new bindings that shadow in-scope bindings by how their initializer relates to the old binding.

## Important APIs/Data Structures
`Shadow` stores per-body maps from symbol to item-local binding ids, paired with the body owner. Helpers include `is_shadow`, `is_local_used_except`, `lint_shadow`, `is_self_shadow`, and `find_init`.

## Control Flow
`check_body` pushes a binding map for non-closure bodies and `check_body_post` pops it. `check_pat` records each binding, skips desugared/macro/dummy identifiers and destructuring assignment desugarings, checks nearest previous same-name bindings in scope, classifies the shadow, then stores the new binding.

## Dependencies
Uses rustc HIR scope trees, pattern and expression traversal, local resolution, body owner kinds, source snippets, and Clippy visitor utilities.

## Integration Points
The public helper `is_local_used_except` is exposed for related lint logic. The pass relies on rustc region scope trees to know whether one binding actually shadows another.

## Risks
Shadowing classification depends on finding the initializer for lets, if lets, matches, and closure arguments. Closures are excluded from map push/pop to keep body scoping behavior consistent.

## Test/Build Signals
Tests should cover self-shadowing via `&x`/`*x`, reuse in expressions, unrelated shadowing, nested scopes, or-pattern repeated bindings, destructuring assignment, match/if-let initializers, closure arguments, macro spans, and scope-tree edge cases.
