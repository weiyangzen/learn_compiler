# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/traits.rs

## Purpose
This module provides trait-related helper queries for IDE features, especially resolving an `impl` block's target trait and mapping implementation associated items back to their trait definitions.

## Important APIs/Data Structures
`resolve_target_trait` returns a `hir::Trait` for trait impls. `get_missing_assoc_items` computes trait items not implemented by an impl. `convert_to_def_in_trait` and `as_trait_assoc_def` normalize associated-item definitions to the corresponding trait-side item when possible.

## Control Flow
Trait resolution extracts the AST trait path from an `ast::Impl`, resolves it through `Semantics`, and accepts only `ModuleDef::Trait`. Missing-item detection converts the impl AST to HIR, collects implemented function/const names separately from type aliases, then filters the target trait's items by name and kind.

## Dependencies
The code depends on `hir` semantic APIs, `syntax::ast` impl/path nodes, `RootDatabase`, `Definition`, and `FxHashSet`.

## Integration Points
These helpers are used by IDE actions that need trait context, such as add-missing-members, navigation from impl items to trait declarations, and definition normalization.

## Risks
Matching is name-based and kind-sensitive. Functions and constants share one namespace here, while type aliases are tracked separately; changes to Rust associated-item namespace rules would need updates. Resolution returns empty results on incomplete semantic data rather than surfacing errors.

## Test/Build Signals
Inline tests build fixtures with `ChangeFixture`, resolve the impl under `$0`, and assert trait names or missing associated-item names.
