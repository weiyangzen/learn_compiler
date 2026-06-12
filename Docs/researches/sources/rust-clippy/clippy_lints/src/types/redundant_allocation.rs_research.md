# Research: sources/rust-clippy/clippy_lints/src/types/redundant_allocation.rs

## Purpose
Implements `REDUNDANT_ALLOCATION`, detecting heap/shared pointer wrappers around existing pointer-like or allocation-owning types.

## Important APIs/Data Structures
`check` handles outer `Box`, `Rc`, and `Arc`; it uses `types::utils::match_borrows_parameter` and HIR lowering for sizedness checks.

## Control Flow
The function first catches wrappers around references, then recognizes nested `Box`/`Rc`/`Arc`. Same-wrapper nesting gets a direct replacement suggestion, while mixed wrappers get explanatory help. Unsized/fat-pointer cases are skipped.

## Dependencies
Uses qpath generic extraction, diagnostic/lang items, `lower_ty`, `TypeVisitableExt`, snippets, and diagnostic builders.

## Integration Points
Dispatched by `types/mod.rs` for path types outside bodies when API-changing lints are permitted.

## Risks
Mixed allocation wrappers may encode ownership semantics, so the lint avoids a single automatic rewrite. Fat pointer reallocation is skipped to avoid changing representation.

## Test/Build Signals
Test `Box<&T>`, `Rc<Rc<T>>`, `Arc<Box<T>>`, mixed wrappers, unsized inner types, generic aliases, and applicability of suggestions.
