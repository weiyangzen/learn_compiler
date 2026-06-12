# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/implicit_static.rs

## Purpose

This file implements lifetime elision hints for implicit `'static` lifetimes on reference types in `static` and free `const` items.

## Important APIs/Data Structures

- `hints` is the entry point and accepts `Either<ast::Static, ast::Const>`.
- `LifetimeElisionHints::Always` gates the feature.
- `ast::Type::RefType` is the only type form handled.
- `TextEdit::insert` creates an edit that inserts `'static ` before the ampersand.
- Output uses `InlayKind::Lifetime`.

## Control Flow

The function exits unless lifetime elision hints are set to `Always`. Associated consts are skipped by checking whether the const parent can be an `AssocItemList`. For static or eligible const items, it examines the item type. If the type is a reference and has no explicit lifetime, it emits a hint after the ampersand token with label `'static` and a lazy edit inserting the lifetime before the ampersand.

## Dependencies

The module uses `either::Either`, `FamousDefs` only for signature consistency, `TextEdit`, syntax AST nodes and `SyntaxKind`, plus crate-local inlay configuration and hint types.

## Integration Points

The main inlay traversal calls this for static and const items. It complements the more general lifetime elision logic in `lifetime.rs`, but targets item-level implicit `'static` behavior.

## Risks

The implementation only handles direct reference types on the item, not nested references. Associated const suppression is syntax-based and intentionally excludes impl-associated constants even though they can contain reference types. The edit insertion point differs from the visual hint position, so clients must rely on the lazy edit.

## Test/Build Signals

Tests cover static references, free const references, trait object references, and suppression inside `impl` associated consts. The fixture uses `LifetimeElisionHints::Always`.
