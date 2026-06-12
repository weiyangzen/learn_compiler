# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/test_data/test_symbols_exclude_imports.txt

## Purpose

`test_symbols_exclude_imports.txt` is an expect-test snapshot for the import-exclusion branch of `symbol_index.rs::tests::test_exclude_imports`. It records workspace-symbol results for `Foo` after `Query::exclude_imports()` is enabled.

## Important APIs and Data Structures

The snapshot is a debug-formatted `Vec<FileSymbol>` with only the original `pub struct Foo` definition. The relevant field is `is_import: false`; the imported `pub use foo::Foo` symbol that appears in the companion snapshot is absent.

## Control Flow

The test builds a two-file fixture with `mod foo; pub use foo::Foo;` and `pub struct Foo;`, marks the workspace root as local, creates `Query::new("Foo")`, calls `query.exclude_imports()`, runs `world_symbols`, and compares the result to this snapshot.

## Dependencies

It depends on `Query::exclude_imports`, `world_symbols`, local-root setup through `LocalRoots`, symbol collection of imports and definitions, and expect-test snapshot comparison.

## Integration Points

This protects clients that want workspace symbols without re-export/import duplicates. It specifically checks that import filtering happens after symbol collection and FST query expansion rather than preventing the original definition from appearing.

## Risks

If `is_import` is misclassified, either imports will leak into filtered results or original definitions may disappear. The snapshot is small, so range/id churn is easy to inspect, but semantic correctness depends on the companion with-imports snapshot too.

## Test and Build Signals

The direct signal is `test_exclude_imports`. A healthy result contains exactly the original `Foo` symbol with `is_import: false` for this fixture.
