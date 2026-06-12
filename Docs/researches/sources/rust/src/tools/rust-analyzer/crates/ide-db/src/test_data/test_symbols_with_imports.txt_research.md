# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/test_data/test_symbols_with_imports.txt

## Purpose

`test_symbols_with_imports.txt` is the companion expect-test snapshot for `symbol_index.rs::tests::test_exclude_imports` before import exclusion is enabled. It records that workspace-symbol search returns both the original definition and its public re-export/import.

## Important APIs and Data Structures

The snapshot is a debug-formatted `Vec<FileSymbol>` containing two `Foo` entries. One points to the struct declaration in `foo.rs` with `is_import: false`; the other points to the `USE_TREE` in `lib.rs` with `is_import: true`. Both share the same HIR definition, demonstrating that imports are indexed as navigable symbol locations.

## Control Flow

The corresponding test constructs the same two-file fixture as the exclude-imports snapshot, sets `LocalRoots`, runs `world_symbols(&db, Query::new("Foo"))`, sorts by `is_import`, and compares the result to this file.

## Dependencies

It depends on HIR import resolution, `SymbolCollector` emitting both definitions and imports, FST symbol lookup through `world_symbols`, stable debug formatting, and expect-test.

## Integration Points

The fixture verifies that workspace symbol search can expose re-export/import locations when callers want them. It pairs with `test_symbols_exclude_imports.txt` to validate `Query::exclude_imports` without changing the underlying collection behavior.

## Risks

Incorrect import indexing can produce duplicate clutter, miss useful re-export navigation points, or confuse import filtering. Because both entries resolve to the same definition, changes must preserve distinct declaration locations and the correct `is_import` flag.

## Test and Build Signals

The direct signal is the first half of `test_exclude_imports`. Expected behavior is two `Foo` symbols sorted with the original definition first and the import/re-export second.
