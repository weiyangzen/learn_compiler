# Research: sources/rust/compiler/rustc_passes/src/diagnostic_items.rs

## Purpose
This file collects `#[rustc_diagnostic_item = "..."]` declarations. Diagnostic items are compiler-known names used by diagnostics to refer to important library or compiler concepts without depending on module paths.

## Important APIs/data structures
The central data structure is `rustc_hir::diagnostic_items::DiagnosticItems`, with `id_to_name` and `name_to_id` maps. `observe_item` reads attributes from an owner. `collect_item` inserts both map directions and detects duplicate names. `diagnostic_items` collects local items. `all_diagnostic_items` merges visible dependencies plus the local crate.

## Control flow
`diagnostic_items` starts with an empty table, iterates every HIR owner and the crate owner, and calls `observe_item`. When an attribute is found, `collect_item` records it. Duplicate names pointing to distinct definitions call `report_duplicate_item`, which gathers local spans where possible and emits `DuplicateDiagnosticItemInCrate`. `all_diagnostic_items` repeats `collect_item` over each user-visible dependency's already-computed diagnostic item map, then the local map, so cross-crate duplicate reporting uses the same path.

## Dependencies
The pass depends on HIR owner iteration, attribute lookup via `find_attr!`, `TyCtxt` crate visibility and name queries, `DefId` identity, and diagnostics from `errors.rs`.

## Integration points
`provide` installs `diagnostic_items` and `all_diagnostic_items` providers. Other compiler diagnostics can query the merged set by symbolic diagnostic-item name and get the stable `DefId` regardless of crate path.

## Risks
The collection assumes diagnostic item names are globally unique among user-visible crates. Hidden dependencies are intentionally skipped by `all_diagnostic_items`, so diagnostics relying on hidden crates should not expect entries there. Duplicate reporting can lack spans for external crates, making crate names important for clarity.

## Test/build signals
Relevant tests cover duplicate diagnostic items in one crate and across dependencies, local crate-owner attributes, and lookup behavior through `tcx.all_diagnostic_items`. Build signals are successful provider registration and stable query results.
