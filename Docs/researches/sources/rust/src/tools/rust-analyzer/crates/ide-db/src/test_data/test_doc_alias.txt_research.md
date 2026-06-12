# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/test_data/test_doc_alias.txt

## Purpose

`test_doc_alias.txt` is an expect-test snapshot for `symbol_index.rs::tests::test_doc_alias`. It records the debug representation of symbols collected from a fixture containing `#[doc(alias = ...)]` attributes on structs.

## Important APIs and Data Structures

The snapshot is a formatted `Vec<(Module, Vec<FileSymbol>)>`. Each `FileSymbol` records `name`, `def`, `DeclarationLocation`, optional `container_name`, alias/import/assoc flags, `do_not_complete`, and marker state. The important semantic distinction in this fixture is `is_alias: true` for doc aliases such as `s1`, `s2`, `mul1`, and `mul2`, while real struct names keep `is_alias: false`.

## Control Flow

The corresponding test builds a single-file `RootDatabase`, walks test-crate modules, collects module symbols with `SymbolCollector::new_module`, sorts them by symbol name, and compares the debug output to this file through `expect_file!`. This file itself has no executable flow; it is consumed as the expected output.

## Dependencies

The fixture depends on `symbol_index.rs` tests, `expect_test::expect_file`, `RootDatabase::with_single_file`, HIR symbol collection, and stable debug formatting for `Module`, `FileSymbol`, `DeclarationLocation`, and syntax pointers.

## Integration Points

It protects the integration between rustdoc alias attributes and workspace symbol indexing. A change in alias extraction, duplicate alias handling, symbol flags, or debug formatting will show up as a snapshot diff here.

## Risks

Snapshot brittleness is the main risk: salsa ids, syntax ranges, or debug formatting can change with unrelated infrastructure changes. Behaviorally, the meaningful risk is losing doc aliases or marking them as real definitions/imports, which would degrade workspace symbol search and completion behavior.

## Test and Build Signals

The signal is the `test_doc_alias` unit test in `symbol_index.rs`. A valid update should preserve real struct symbols plus alias symbols with correct `is_alias` flags and declaration locations unless symbol collection behavior intentionally changes.
