# Research: sources/rust-clippy/clippy_lints/src/types/utils.rs

## Purpose
Provides small shared helpers for the `types` lint group.

## Important APIs/Data Structures
`match_borrows_parameter` returns the span of a borrow-like generic argument when a path wraps a reference.

## Control Flow
The helper examines the first generic type argument of a `QPath` and returns its span when the argument's HIR kind is `TyKind::Ref`; otherwise it returns `None`.

## Dependencies
Uses `qpath_generic_tys`, HIR `TyKind`, `LateContext`, and spans.

## Integration Points
Currently used by `redundant_allocation.rs` to detect `Box<&T>`, `Rc<&T>`, and `Arc<&T>` patterns.

## Risks
The helper is intentionally narrow and only catches syntactic reference type arguments, not aliases to references.

## Test/Build Signals
Indirect tests should verify redundant-allocation linting for direct reference generics and no lint for type aliases or non-reference generics.
