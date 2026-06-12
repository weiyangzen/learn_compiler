# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_identity.rs

## Purpose
Detects unnecessary `.map(identity)` calls on iterators, `Option`, and `Result`, and suggests removing the map.

## Important APIs/Data Structures
The entry point is `check(cx, expr, caller, map_arg, name, _map_span)`. It uses `is_expr_untyped_identity_function` to recognize identity arguments and mutability helpers to repair follow-up mutable method calls.

## Control Flow
The function confirms the method belongs to `Iterator` or the caller type is `Option`/`Result`, checks the map argument is identity, and trims the call span after the caller. It emits `MAP_IDENTITY` with removal edits. If the mapped expression becomes a mutable pointer use and the caller binding is not mutable, it either adds a multipart suggestion inserting `mut` or downgrades applicability and adds a note.

## Dependencies
Uses Clippy diagnostics, snippets, identity-function detection, copy detection, mutability checks, local path projection lookup, rustc HIR nodes, and type-based method resolution.

## Integration Points
Called for map-like methods in the methods lint pass. Emits through `MAP_IDENTITY`.

## Risks
Removing identity map on `Copy` iterators can change which iterator instance is mutated, so applicability is downgraded. Mutable receiver requirements are also handled conservatively.

## Test/Build Signals
Tests should include iterators, options, results, mutable pointer outputs, immutable bindings needing `mut`, copy iterators, non-identity closures, and custom `map` methods.
