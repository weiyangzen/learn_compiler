# Research: sources/rust/src/librustdoc/json/import_finder.rs

## Purpose

This file finds all items imported through `pub use` entries before JSON rendering. The JSON backend uses this information to retain selected stripped modules so re-exported content does not become orphaned.

## Important APIs and Data Structures

- `get_imports(krate)` folds the cleaned crate and returns the crate plus a `DefIdSet` of imported item IDs.
- `ImportFinder` stores the collected `imported` set.
- The `DocFolder` implementation inspects `clean::ImportItem` values and records `ImportSource.did` when present.

## Control Flow

`get_imports` constructs an `ImportFinder`, folds the entire crate, and returns both the possibly folded crate and the collected set. `fold_item` records import targets and otherwise recurses through child items with `fold_item_recur`.

## Dependencies

The module depends on `rustc_hir::def_id::DefIdSet`, `crate::clean::{Import, ImportSource, Item}`, and the generic rustdoc folding API in `crate::fold::DocFolder`.

## Integration Points

- `JsonRenderer::init` calls `get_imports` and stores the resulting `imported_items`.
- `JsonRenderer::convert_item` checks `imported_items` when deciding whether a stripped module should still become a JSON module with `is_stripped`.

## Risks

Only imports with a concrete `did` are recorded. If import source representation changes or glob reexports lose target IDs, JSON can drop necessary containing modules. The folder currently does not transform items, but any future fold behavior would affect the crate passed to rendering.

## Test and Build Signals

Rustdoc JSON reexport tests, especially stripped module and glob reexport cases, should catch regressions. Build errors catch structural changes to `ImportItem` or `ImportSource`.
