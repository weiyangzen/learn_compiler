# Research: sources/rust/src/librustdoc/fold.rs

## Purpose
This file defines a generic fold/traversal framework for rustdoc's cleaned AST. It lets passes transform or filter `clean::Item`s while recursively walking modules, type members, trait items, impl items, variants, type-alias inner forms, and external trait contents.

## Important APIs/data structures
- `strip_item(item)` wraps an item kind in `StrippedItem` unless already stripped.
- `DocFolder` is the main trait. Implementers override `fold_item` for custom behavior and normally use the default recursive helpers.
- `fold_inner_recur`, `fold_item_recur`, `fold_mod`, and `fold_crate` are default recursion methods.

## Control flow
`fold_item` defaults to `Some(fold_item_recur(item))`, allowing implementers to drop items by returning `None`. `fold_inner_recur` matches each `ItemKind` and recursively filters child item vectors where applicable. Leaf item kinds are returned unchanged. `fold_item_recur` preserves `StrippedItem` wrapping while folding the inner kind. `fold_crate` folds the root module and all external trait item lists.

## Dependencies
The file depends on `crate::clean::*` for all cleaned AST types and `std::mem` for taking external trait item vectors.

## Integration points
Many rustdoc passes and `formats/cache.rs` use `DocFolder` to traverse and transform the cleaned crate. `strip_item` supports privacy/coverage passes that retain placeholders while hiding contents.

## Risks
`fold_inner_recur` treats an incoming top-level `StrippedItem` as unreachable, so callers must enter through `fold_item_recur` when preserving stripped wrappers. New `ItemKind` variants require updating this match or they will fail to compile. Dropping items via `filter_map` can alter ordering and parent assumptions for downstream passes.

## Test/build signals
No local tests are present. Exhaustive matching over `ItemKind` gives strong compile-time signals when the clean AST changes. Behavioral coverage comes from rustdoc pass and render tests.
