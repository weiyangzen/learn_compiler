# Research: sources/rust-clippy/clippy_lints/src/redundant_pub_crate.rs

## Purpose
This file implements `REDUNDANT_PUB_CRATE`, which warns when `pub(crate)` is used on an item inside a private module where crate visibility is misleading or redundant.

## Important APIs/Data Structures
`RedundantPubCrate` stores an `is_exported` stack tracking whether the current module nesting is exported. `is_ignorable_export` filters macro exports and list-stem imports.

## Control Flow
`check_item` checks whether the item visibility is restricted to the crate, the item is not effectively exported, the parent module stack says the current module is private, the item is not an ignored use/macro item, and the span is not from an external macro. It suggests replacing `pub(crate)` with `pub`. Module items push their exported status, and `check_item_post` pops it.

## Dependencies
It uses rustc effective visibility analysis, item kinds, use kinds, definition kinds, `CRATE_DEF_ID`, session source-map access, and diagnostic suggestions.

## Integration Points
The lint is a late item pass and depends on effective visibility information computed by rustc. It must maintain balanced module traversal state.

## Risks
The stack must remain balanced across item traversal. Public API semantics can be subtle for reexports and macros, so special ignored cases avoid noisy diagnostics.

## Test/Build Signals
Tests should cover private modules, exported modules, nested modules, `use` items, macro exports, external macros, and span of suggested visibility. Build signals include effective visibility or item-kind API changes.
