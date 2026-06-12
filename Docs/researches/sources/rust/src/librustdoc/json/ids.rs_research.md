# Research: sources/rust/src/librustdoc/json/ids.rs

## Purpose

This file manages JSON item IDs for rustdoc JSON output. It bridges the mismatch between compiler `DefId`s and `rustdoc_json_types::Id`, where one compiler definition can produce multiple JSON items or synthesized items.

## Important APIs and Data Structures

- `IdInterner` is an `FxHashMap<FullItemId, types::Id>` stored in `JsonRenderer`.
- `FullItemId` combines a main `DefId`, an optional extra `DefId`, and an optional symbol name.
- `JsonRenderer::id_from_item_default` creates an ID from a `clean::ItemId` without import-specific disambiguation.
- `JsonRenderer::id_from_item` handles imports specially by including the imported target `DefId`.
- `id_from_item_inner` computes the key, fills missing names from primitive doc attributes or `tcx.opt_item_name`, and interns a sequential JSON ID.

## Control Flow

Callers pass a `clean::ItemId`, optional name, and optional imported ID. Blanket and auto impl IDs are decomposed into a primary type and extra impl/trait ID. The method then normalizes the display name and interns the resulting `FullItemId`, allocating the next numeric `types::Id` when the key is first seen.

## Dependencies

The module depends on `rustc_hir::def_id::DefId`, `rustc_hir::find_attr`, `rustc_span::Symbol`, `rustdoc_json_types`, `crate::clean`, and `JsonRenderer`. The primitive-name fallback uses `#[rustc_doc_primitive]` metadata through `TyCtxt`.

## Integration Points

- `json/conversions.rs` asks for IDs whenever converting item references.
- `json/mod.rs` uses IDs for crate root, path summaries, index keys, impl references, and trait implementors.
- Import conversion relies on `id_from_item` to split multi-namespace reexports correctly.

## Risks

The interner generates order-dependent numeric IDs, so traversal changes can affect JSON output even when semantic content is stable. Missing `extra_id` data can collapse distinct JSON items. Primitive modules use a workaround based on attributes and names, which is fragile around standard-library private documentation.

## Test and Build Signals

Rustdoc JSON reexport tests and primitive documentation tests are the main behavioral signals. Build failures catch `ItemId` shape changes. Snapshot-style JSON tests reveal accidental ID merging or churn.
