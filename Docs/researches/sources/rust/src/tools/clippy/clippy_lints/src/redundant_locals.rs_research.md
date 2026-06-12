# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_locals.rs

## Purpose
Implements `REDUNDANT_LOCALS`, warning on redundant rebindings such as `let x = x;` that do not intentionally affect assignment, drop order, or closure capture behavior.

## Important APIs/Data Structures
Helpers include `is_by_value_closure_capture`, `find_binding`, and `affects_assignments`. The lint inspects `LetStmt` patterns, path initializers, binding modes, and mutability.

## Control Flow
`check_local` requires a plain by-value binding with no type annotation, initialized by a same-name local path. It verifies the original binding mutability, excludes assignment-affecting mutable rebindings, ordered-drop types, macro/proc-macro code, async desugarings, and move-forcing closure captures.

## Dependencies
Uses `clippy_utils` drop-order and proc-macro helpers, rustc HIR resolution, closure capture information, scope queries, and type checking.

## Integration Points
Runs as a late local-binding lint and depends on rustc closure capture data to avoid changing `'static` or move semantics.

## Risks
Rebinding can intentionally shorten lifetimes, alter drop timing, or force captures. The lint avoids `needs_ordered_drop` types but still needs focused tests around subtle lifetime and assignment cases.

## Test/Build Signals
Tests should cover plain redundant locals, mutable bindings across scopes, type annotations, by-ref patterns, ordered-drop types, async desugaring, proc macros, and closure move-capture examples.
