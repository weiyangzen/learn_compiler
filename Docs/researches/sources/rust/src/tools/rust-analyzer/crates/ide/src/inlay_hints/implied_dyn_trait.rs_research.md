# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/implied_dyn_trait.rs

## Purpose

This file implements hints for omitted `dyn` in trait object types. It marks trait paths or dyn-trait syntax where the source relies on implicit `dyn`.

## Important APIs/Data Structures

- `hints` is the entry point and accepts either `ast::PathType` or `ast::DynTraitType`.
- `Semantics::resolve_trait` verifies path types that are trait references.
- `InlayKind::Dyn` identifies generated hints.
- `TextEdit::insert` provides a source edit inserting `dyn `.
- Syntax filters check `TypeBound`, `TypeAnchor`, `Impl`, parenthesized types, and `for` types.

## Control Flow

The function exits unless `implied_dyn_trait_hints` is enabled. For a path type, it climbs through wrapping `ParenType` and `ForType` parents, then skips contexts where the path is a bound, type anchor, or trait position of an impl. It verifies the path resolves to a trait and uses the path range. For `DynTraitType`, it skips nodes that already have a `dyn` token and uses the dyn-trait range.

It emits a before-position `dyn` hint with right padding and a lazy edit inserting `dyn ` at the range start.

## Dependencies

The implementation uses `either::Either`, `FamousDefs`, `TextEdit`, syntax AST nodes, and crate-local inlay hint types.

## Integration Points

The inlay hint traversal calls this for type syntax that might represent trait objects. It interacts with sized-bound hints in tests because both can be enabled for the same fixture.

## Risks

The filtering around impls is subtle: trait impl headers and incomplete impls should not be treated as trait object types. Parenthesized and higher-ranked forms require careful ancestor handling. Incorrect trait resolution would either miss hints or insert invalid `dyn`.

## Test/Build Signals

Tests cover path trait object hints, missing dyn in compound bounds, edit generation, HRTB bound suppression, and parenthesized trait object syntax.
