# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/import_map.rs

## Purpose

`import_map.rs` builds a searchable map of publicly exported items for a crate, including reexports and selected trait associated items. It powers dependency import search and path-finding for auto-import and path qualification.

## Important APIs and Data Structures

- `ImportInfo` stores importable name, containing module, doc-hidden flag, unstable flag, and completion policy.
- `ImportMap` stores `item_to_info_map`, sorted `importables`, and an FST map for fast name lookup.
- `ImportMap::of` is a salsa tracked query; `import_info_for` retrieves paths for a concrete item.
- `SearchMode` supports exact, fuzzy subsequence, and prefix matching.
- `AssocSearchMode` controls whether associated items are included, excluded, or searched exclusively.
- `Query` wraps query text, lowercase text, search mode, association mode, and case sensitivity.
- Public search API: `search_dependencies(db, krate, query) -> FxHashSet<(ItemInNs, Complete)>`.

## Control Flow

`import_map_query_impl` collects public exports, sorts importable names case-insensitively, deduplicates entries, and builds an FST whose values encode ranges in the sorted importables vector. `collect_import_map` walks public modules starting at the crate root, records public items and reexports with attribute-derived flags, descends into public modules, and adds trait associated function/const items for importable traits. `search_dependencies` unions FST searches across dependency import maps and delegates to `search_maps`, which expands encoded ranges, filters associated-item mode and exact case-sensitive semantics, and returns item/completion pairs.

## Dependencies

The file depends on `base_db::Crate`, `fst`, `smallvec`, `rustc_hash::FxHashSet`, `itertools`, `span::Edition`, `DefDatabase`, `crate_def_map`, `TraitItems`, `AttrFlags`, `Complete`, `ItemInNs`, visibility data, modules, traits, associated item IDs, and import/extern-crate metadata.

## Integration Points

`find_path.rs` consumes `ImportMap::of` and `import_info_for` to find dependency paths. Completion and auto-import code can use `search_dependencies` with `Query` builders. The internal tests format maps and dependency searches to validate import discovery and ranking inputs.

## Risks

Only public exports are collected, so visibility filtering must be correct for reexports and cross-crate modules. Case-insensitive FST indexing is ASCII-oriented in sorting/insertion while final filtering handles query modes separately, so Unicode and case-sensitive behavior need tests. Trait associated type aliases are intentionally ignored because they require qualified syntax. Doc-hidden, unstable, and completion-suppression flags must propagate from imports and items accurately.

## Test/Build Signals

The internal test suite covers smoke imports, shortest-path preference inputs, type/macro/module reexports, cyclic module reexports, private macros, namespace separation, fuzzy trait/assoc searches, associated-item filtering, search modes, case sensitivity, and Unicode function names. Build signals include successful FST construction and stable equality/debug behavior based on `item_to_info_map`.
