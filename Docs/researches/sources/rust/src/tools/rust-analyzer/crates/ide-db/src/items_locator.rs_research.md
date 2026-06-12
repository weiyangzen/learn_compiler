# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/items_locator.rs

## Purpose
This module searches the current crate and dependencies for importable items by exact, prefix, or fuzzy name. It exists because local project symbols and external dependency import maps have different storage and query APIs.

## Important APIs/data structures
`DEFAULT_QUERY_SEARCH_LIMIT` provides a conservative shared search cap. `AssocSearchMode` is re-exported from HIR import maps. `items_with_name` returns `(ItemInNs, Complete)` pairs from both local and external sources. `items_with_name_in_module` searches a single module symbol index and invokes a callback. Internally, `find_items` combines `symbol_index::Query` for local crates and `import_map::Query` for dependencies.

## Control flow
`items_with_name` translates `NameToImport` into paired local/external queries, preserving exact/prefix/fuzzy mode, association search mode, and case sensitivity. `find_items` first builds an iterator over external importables via `krate.query_external_importables`, then collects local crate results through `symbol_index::Query::search`, converting macros into the macro namespace and other module defs into `ItemInNs`. The result chains local hits before dependency hits.

## Dependencies
The module depends on HIR crates/modules/import maps, `either`, local `RootDatabase`, `NameToImport`, and `symbol_index::{Query, SymbolIndex}`.

## Integration points
`import_assets.rs` uses this module as its main item discovery backend for auto-imports and trait-associated item searches. Completion and assists indirectly depend on its local-versus-external search behavior.

## Risks
The FIXME notes allocation from collecting local results; callback-driven search would reduce memory churn. Result ordering can affect completion ranking. Query behavior must stay aligned between local symbol indexes and external import maps, especially for associated item search.

## Test/build signals
There are no local tests here. Signals come from import completion and auto-import behavior that exercise exact, prefix, fuzzy, and associated-item lookups.
