# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests/incremental.rs

## Purpose

This file tests incremental query behavior for name resolution. It verifies that edits inside function bodies, macros, attributes, and item trees do not unnecessarily recompute crate def maps or item expansions when the public item structure is unchanged.

## Important APIs and data structures

- `check_def_map_is_not_recomputed` runs a before/after edit scenario and asserts query execution counts.
- `execute_assert_events` logs Salsa events through `TestDB::log_executed` and compares them with expected query names.
- Tests use `TestDB::with_position`, `TestDB::with_many_files`, `set_file_text`, `crate_def_map`, and fixture cursor markers.
- Salsa event names are treated as observable test signals.

## Control flow

The tests create a database from a fixture, compute a def map once, edit file text at the marked position or in a selected file, recompute the def map or module item count, and assert which Salsa queries executed. Separate cases cover crate metadata changes, function body edits, macro body edits, attribute edits, macro-heavy files, item expansions, and item-tree parsing reuse.

## Dependencies

This file depends on `TestDB` event logging, Salsa query instrumentation, base-db file updates, fixture support, `crate_def_map`, and name-resolution/item-tree queries. It indirectly depends on macro expansion queries because several tests assert that macro-related expansions are or are not invalidated.

## Integration points

Incremental behavior is a cross-cutting integration point between source database durability, parsing, item tree lowering, macro expansion, def-map collection, and module scope dumping. These tests prevent routine editing operations from invalidating expensive global name-resolution data.

## Risks

The tests assert internal query names and counts, so legitimate query graph refactors can require snapshot updates. Conversely, overly broad expected lists can hide performance regressions. Macro-heavy scenarios are especially fragile because small changes to expansion dependency tracking may alter event order or count while preserving semantic output.

## Test/build signals

Run `nameres::tests::incremental`. Key signals are no recomputation of unrelated def maps, no crate-def-map invalidation for body-only edits, preserved item expansion counts, and the exact `expect` snapshots in `execute_assert_events`.
