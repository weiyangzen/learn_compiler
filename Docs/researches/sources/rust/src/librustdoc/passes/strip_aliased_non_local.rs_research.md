# Research: sources/rust/src/librustdoc/passes/strip_aliased_non_local.rs

## Purpose
This pass strips private or hidden non-local items that appear under type aliases, without stripping the type alias itself.

## Important APIs/Data Structures
`STRIP_ALIASED_NON_LOCAL` is the pass descriptor. `AliasedNonLocalStripper` visits the whole crate and delegates only inside `TypeAliasItem` nodes. `NonLocalStripper` strips individual nested items based on `DefId`, doc-hidden state, and visibility.

## Control Flow
`strip_aliased_non_local` constructs `AliasedNonLocalStripper` and folds the crate. When a type alias is encountered, it creates a `NonLocalStripper` and calls `fold_item_recur` rather than `fold_item` so the alias node itself remains. The nested stripper replaces non-local doc-hidden or explicitly non-public items with `StrippedItem`, then continues recursion.

## Dependencies
The pass depends on clean items, `DocFolder`, `strip_item`, `TyCtxt`, and rustc `Visibility`.

## Integration Points
It is part of the default rustdoc pass schedule before the broader hidden/private stripping passes. It protects type alias documentation from exposing private internals from external crates.

## Risks
The file notes that non-local currently means not local to the crate and may not reflect workspace boundaries. Items with inherited visibility default to not stripping, which avoids over-stripping but may preserve more than expected.

## Test/Build Signals
No local tests are defined. Behavior should be covered by rustdoc tests around type aliases to private external components.
