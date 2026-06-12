# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/goto_implementation.rs

## Purpose

This file implements "Go to Implementation" for types, traits, type aliases, builtin types, and trait-associated functions or constants. It returns impl blocks or implemented trait items related to the symbol under the cursor.

## Important APIs/Data Structures

`GotoImplementationConfig` contains `filter_adjacent_derive_implementations`, which suppresses derive-generated impls adjacent to an ADT when requested. The main API is `pub(crate) fn goto_implementation(db, config, FilePosition) -> Option<RangeInfo<Vec<NavigationTarget>>>`.

Helper functions are `impls_for_ty`, `impls_for_trait`, and `impls_for_trait_item`. They use `hir::Impl::all_for_type` and `hir::Impl::all_for_trait`, then convert impls or associated items with `TryToNav`.

## Control Flow

The entry point parses the file and picks an identifier-like token. It descends exactly into macros, classifies each token parent as a name-like AST node, and resolves it to a `Definition` through `NameClass` or `NameRefClass`.

Definitions are dispatched by kind. Traits map to all impls for that trait. ADTs map to all impls for the ADT type, optionally filtering derive-generated impls. Type aliases and builtin types map to impls for their resolved type. Functions and consts are treated as associated items: the code finds their container or implemented trait and then returns matching same-name items from all impls of that trait. Unsupported definitions are ignored.

## Dependencies

The file depends on HIR `Semantics`, `Definition`, `Impl`, and `AsAssocItem`. It uses `ide_db` name classifiers and `pick_best_token`, plus syntax AST name-like casts. Navigation conversion is delegated to crate-level `TryToNav`.

## Integration Points

The feature feeds editor implementation navigation through `RangeInfo<Vec<NavigationTarget>>`. Its result model aligns with other goto features. Hover actions can surface implementation navigation separately, and this file supplies the underlying behavior used by the analysis API for implementation lookup.

## Risks

The feature depends on global impl discovery, which can be sensitive to crate graph, macro expansion, local items, generic aliases, and builtin lang items. Filtering derive-generated impls relies on `sema.impl_generated_from_derive`, so derive expansion attribution changes can alter results. Trait item lookup is name-based within impl items, so associated item naming and container resolution must remain precise.

## Test/Build Signals

Embedded tests cover single and multiple impl blocks, multiple modules and files, trait impls, builtin derives, type aliases, generic ADTs, builtin primitive impls, trait functions and associated constants, local items inside blocks, and filtering adjacent derives. The tests compare sorted file ranges from navigation targets against fixture annotations.
