# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/symbol_index.rs

## Purpose

`symbol_index.rs` provides rust-analyzer's workspace/dependency symbol search. It builds incremental FST-backed symbol indexes per local module, per library source root, and for extern-prelude crate roots, then queries their union with fuzzy, exact, or prefix matching.

## Important APIs and Data Structures

`Query` stores the item query, lowercase query, path filter, crate anchoring flag, `SearchMode`, `AssocSearchMode`, case-sensitivity, type-only filtering, library/local scope, and import-exclusion flag. Public mutators include `only_types`, `libs`, `fuzzy`, `exact`, `prefix`, `assoc_search_mode`, `case_sensitive`, and `exclude_imports`.

`crate_symbols` returns module indexes for a crate. `world_symbols` selects indexes based on crate-search, path-filter, library, or workspace mode and returns matching `FileSymbol`s. `resolve_path_to_modules` resolves `foo::bar::Item` style filters into modules. `SymbolIndex` stores sorted `FileSymbol`s and an `fst::Map<Vec<u8>>` mapping lowercased symbol names to packed symbol-slice ranges.

## Control Flow

`Query::new` parses path syntax, including leading `::` for crate anchoring and trailing `::` for module browsing. `world_symbols` handles `::` crate browsing through `extern_prelude_symbols`, path-constrained lookup through `resolve_path_to_modules`, dependency lookup through `LibraryRoots`, and normal workspace lookup through `LocalRoots` and `source_root_crates`. Local and library indexes are warmed in parallel before query execution.

`SymbolIndex::new` sorts symbols case-insensitively, groups equal lowercased names, packs each group range into a `u64`, and builds an FST map. `Query::search` builds the appropriate FST automaton, unions all selected maps, and `search_maps` expands each indexed range, filters by type-only/assoc/import/hidden-name options, applies final `SearchMode::check`, and invokes a callback that can stop via `ControlFlow`.

## Dependencies

The module depends on `fst` for map construction and automata, `rayon` for parallel index warming and sorting, `hir` for crates, modules, symbol collection, import search modes, and `FileSymbol`, `base_db` for local/library roots and crate origins, `salsa::Update` for tracked index replacement, `itertools::Itertools`, and local `RootDatabase`.

## Integration Points

This backs LSP workspace-symbol search and rust-analyzer navigation by name. It integrates with HIR symbol collection, crate/module topology, local versus library source roots, extern prelude crate exposure, and test-data snapshots under `src/test_data`. Query syntax also supports rust-analyzer's `#` and `*` workspace-symbol conventions through higher-level configuration that sets the `Query` flags.

## Risks

Index correctness depends on `SymbolCollector` output, stable sorting/grouping, and correct range packing. Path-filter resolution must balance crate names, local modules, re-exports via `modules_in_scope`, case sensitivity, and anchoring; mistakes produce empty or overly broad results. Library indexing deliberately avoids per-module tracked indexes, so performance and memory behavior differ from local roots. Hidden `__` symbol filtering, import exclusion, and associated-item filtering can surprise callers if query flags are mismatched.

## Test and Build Signals

The local tests cover symbol collection snapshots, doc aliases, import exclusion snapshots, path query parsing, path and nested-module search, case-insensitive paths, absolute paths, wrong paths, crate-root browsing, fuzzy crate search, and re-exported module paths. Snapshot outputs are stored in the listed `test_data` files. Build signals are successful `ide-db` tests and stable expect-test output after symbol collector or query behavior changes.
