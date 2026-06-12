# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/test_data/test_symbol_index_collection.txt

## Purpose

`test_symbol_index_collection.txt` is the main expect-test snapshot for `symbol_index.rs::tests::test_symbol_index_collection`. It records which symbols are collected from a multi-file fixture containing macros, ADTs, impl methods, trait items, constants, statics, aliases, modules, unnamed consts, and re-export imports.

## Important APIs and Data Structures

The snapshot is a debug-formatted list of modules paired with sorted `FileSymbol`s. Each symbol includes its name, HIR definition, `DeclarationLocation`, optional containing item, and flags for doc aliases, associated items, imports, and completion suppression. It captures symbols from `/main.rs` and `/b_mod.rs`, including macro-produced items, renamed macro imports, associated functions, trait methods, nested module items, and `pub(self) use` imports.

## Control Flow

The test fixture is loaded with `RootDatabase::with_many_files`. For each module in the test crate, `SymbolCollector::new_module` gathers symbols without library mode, sorts by name, and compares the debug representation against this snapshot. The text file is passive expected data.

## Dependencies

It depends on the symbol collector, HIR lowering/name resolution, module discovery, macro item collection, import handling, syntax pointer ranges, salsa id debug formatting, and `expect_test`.

## Integration Points

This fixture anchors the behavior of `SymbolIndex::module_symbols` inputs. It is important for workspace symbol search, symbol navigation, and completion-related symbol inventories because it verifies both original declarations and import/re-export symbols collected from realistic Rust module syntax.

## Risks

The file is large and sensitive to debug-format and id churn, so reviewers must separate mechanical snapshot changes from semantic regressions. Meaningful regressions include missing macro-generated symbols, accidentally indexing inner function-local items, wrong `is_assoc` or `is_import` flags, lost doc aliases/import renames, and incorrect source ranges.

## Test and Build Signals

The primary signal is the `test_symbol_index_collection` unit test. After intentional collector changes, the snapshot should be regenerated only when the new set of symbols and flags is understood. Build-level confirmation should include all `symbol_index.rs` tests because this broad snapshot interacts with import exclusion and path search behavior.
