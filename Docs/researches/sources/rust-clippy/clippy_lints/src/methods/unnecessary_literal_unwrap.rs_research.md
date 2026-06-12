# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_literal_unwrap.rs

## Purpose
Detects unwrap/expect-style calls on literal `Some`, `None`, `Ok`, or `Err` values.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `get_ty_from_args` extracts explicit generic type arguments to decide whether a machine rewrite is safe.

## Control Flow
The check finds the receiver initializer, rejects macro-origin initializers, and classifies it as `Some`, `None`, `Ok`, or `Err`. It then emits a diagnostic with multipart suggestions for safe cases: removing wrappers, replacing impossible unwraps with `panic!`, converting `None.unwrap_or_default()` to `Default::default`, and removing surrounding unsafe blocks for unchecked unwraps where possible.

## Dependencies
Uses `expr_or_init`, constructor/language-item resolution, generic argument inspection, type printing, HIR parent block inspection, and multipart diagnostics.

## Integration Points
Emits `UNNECESSARY_LITERAL_UNWRAP` for unwrap-family method calls.

## Risks
Explicit type arguments can be needed for inference, so some cases fall back to span help rather than automatic rewriting. Unsafe-block removal is limited to simple enclosing blocks.

## Test/Build Signals
Tests should include all literal constructors, `unwrap`, `expect`, `unwrap_or`, `unwrap_or_else`, checked and unchecked variants, explicit generic args, bindings, and macro-origin initializers.
