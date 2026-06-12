# Research: sources/rust-clippy/clippy_lints/src/shadow.rs

## Purpose
This file implements the shadowing restriction lints `SHADOW_REUSE`, `SHADOW_SAME`, and `SHADOW_UNRELATED`. It classifies local rebinding by whether the new binding reuses the old value, is just a reference/deref transformation of it, or is unrelated.

## Important APIs/Data Structures
`Shadow` stores a stack of `(symbol-to-local-ids map, body owner)` entries. `is_shadow` checks region-scope containment. `is_local_used_except`, `lint_shadow`, `is_self_shadow`, and `find_init` classify the initializer relationship.

## Control Flow
`check_body` pushes tracking state for non-closure bodies, and `check_body_post` pops it. `check_pat` processes binding patterns, skips desugarings, expansions, dummy identifiers, destructuring assignment desugarings, and repeated or-pattern bindings. It checks prior bindings of the same name in reverse order, verifies scope shadowing, emits the closest applicable shadow lint, and then records the new binding.

## Dependencies
The lint uses rustc HIR pattern/body/scope APIs, region scope trees, expression visitors, Clippy snippets and path resolution helpers, fx hash maps, and diagnostic span notes.

## Integration Points
It is a late pattern lint with per-body state. It intentionally does not track closure bodies as separate shadow scopes, avoiding cross-closure confusion.

## Risks
Shadow classification depends on finding the initializer for lets, if-let, match arms, and closure arguments. It must avoid compiler desugarings and or-pattern repeated bindings to prevent false positives.

## Test/Build Signals
Tests should cover same-name rebindings, self-reference forms like `let x = &x`, reuse expressions, unrelated initializers, pattern arms, if-let, closure arguments, destructuring assignment, or-patterns, nested scopes, and closures. Build risks include HIR parent traversal and scope-tree APIs.
