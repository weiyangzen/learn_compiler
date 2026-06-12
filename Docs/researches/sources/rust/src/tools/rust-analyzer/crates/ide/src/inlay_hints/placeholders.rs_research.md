# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/placeholders.rs

## Purpose

This file implements type placeholder hints for inferred `_` types. It shows the resolved type next to placeholder syntax when regular type hints are enabled.

## Important APIs/Data Structures

- `type_hints` is the entry point for `ast::InferType`.
- `Semantics::resolve_type` resolves `Type::InferType`.
- `label_of_ty` renders the resolved type label.
- Output uses `InlayKind::Type`.

## Control Flow

The function exits unless type hints are enabled and inferred-type hints are not hidden. It reads the placeholder syntax range, resolves the placeholder type, renders it, prepends `= ` to the label, and pushes an after-position hint with left padding.

## Dependencies

The file depends on `hir::DisplayTarget`, `FamousDefs`, syntax AST `InferType` and `Type`, and crate-local inlay helper `label_of_ty`.

## Integration Points

The main inlay traversal calls this for `_` type syntax. It uses the same type rendering pipeline as binding and chaining hints so type shortening and linked locations remain consistent.

## Risks

The feature depends on successful inference. Unknown or unresolved placeholders produce no hint through the `?` return path. It intentionally has no text edit, because the placeholder already occupies the source position and replacing it may need more formatting context.

## Test/Build Signals

Tests cover inferred tuple, generic, array length/element, and cast placeholders, plus suppression when `hide_inferred_type_hints` is enabled.
