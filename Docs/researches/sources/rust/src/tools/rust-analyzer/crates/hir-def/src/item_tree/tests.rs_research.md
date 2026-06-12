# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_tree/tests.rs

## Purpose
`item_tree/tests.rs` contains expect tests for `ItemTree::pretty_print`. It locks down the lowered shape of imports, extern blocks, ADTs, miscellaneous items, modules, macros, visibility, and injected crate attributes.

## Important APIs and Data Structures
The local `check` helper uses `TestDB::with_single_file`, retrieves `db.file_item_tree(file_id.into(), db.test_crate())`, prints it with `Edition::CURRENT`, and compares against `expect_test::Expect`.

Tests cover: `imports`, `extern_blocks`, `adts`, `misc`, `modules`, `macros`, `pub_self`, `crate_attrs_should_preserve_order`, `crate_attrs_with_disabled_cfg_injected`, and `crate_attrs_with_disabled_cfg_in_source`.

## Control Flow
Each test provides a rust-analyzer fixture string, lowers it through the normal database query path, pretty-prints the item tree, and asserts exact text. Fixture directives such as `crate-attr:` exercise injected crate attribute handling before ordinary source attributes.

The tests intentionally check that body contents are omitted while name-resolution-relevant shape is retained: item names, visibility, AST IDs, attrs, use trees, extern children, struct shape, macro expand target, and cfg-disabled attr cutoffs.

## Dependencies
The file depends on `expect_test`, `span::Edition`, `test_fixture::WithFixture`, `DefDatabase`, and `TestDB`. It indirectly exercises `item_tree.rs`, `item_tree/lower.rs`, `item_tree/attrs.rs`, and `item_tree/pretty.rs`.

## Integration Points
These tests are the main contract for item-tree debug output and a practical regression suite for lowering changes. They also verify interactions with crate fixture parsing, extra crate attrs, cfg evaluation, and syntax AST ID generation.

## Risks
Expect tests are intentionally brittle around formatting and AST ID display. Legitimate changes to AST ID generation, pretty-printer formatting, or attribute filtering require careful expect updates. Because the tests use pretty output, they may miss internal data changes not reflected in the printer.

## Test/Build Signals
Running the `hir-def` crate tests should execute this file under `#[cfg(test)]`. Failures usually identify lowered item shape or pretty-printer regressions rather than runtime panics in downstream name resolution.
