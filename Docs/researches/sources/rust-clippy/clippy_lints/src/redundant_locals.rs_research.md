# Research: sources/rust-clippy/clippy_lints/src/redundant_locals.rs

## Purpose
This file implements `REDUNDANT_LOCALS`, which detects redundant rebinding of a local to itself, such as `let x = x;`, when it does not meaningfully change behavior.

## Important APIs/Data Structures
Key helpers are `find_binding`, `affects_assignments`, and `is_by_value_closure_capture`. The lint checks HIR `LetStmt` patterns, binding modes, mutability, path resolution, scopes, drop ordering, and closure capture modes.

## Control Flow
`check_local` recognizes a plain by-value binding without type ascription initialized by a single-segment path of the same name. It resolves the previous binding, confirms matching mutability, rejects assignment-affecting mutable rebinding across scopes, rejects types needing ordered drop, rejects macro/proc-macro origins, and rejects rebindings used to force by-value closure capture. It then emits a lint with a note pointing to the original binding.

## Dependencies
The file depends on rustc HIR nodes, pattern APIs, closure capture metadata, `PlaceBase`, desugaring kinds, and Clippy utilities for proc-macro detection and drop-order analysis.

## Integration Points
It is a standalone late lint over local statements. It overlaps conceptually with `shadow.rs` but focuses on semantically redundant self-rebinding rather than general shadowing policy.

## Risks
`let x = x;` can intentionally affect drop timing, assignment behavior, stack layout, or closure capture. The code includes targeted filters for the behaviorally significant cases it can prove.

## Test/Build Signals
Tests should cover immutable and mutable locals, scope boundaries, type ascription, ordered-drop types, async desugaring, proc macros, and closure move-capture examples. Build risks include closure capture or HIR scope API changes.
