# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_tree/pretty.rs

## Purpose
`item_tree/pretty.rs` provides the debug printer for `ItemTree`. Its output is used by tests and tooling to inspect the compact item representation without printing full bodies or full field data.

## Important APIs and Data Structures
`print_item_tree` is the file entry point. It constructs a `Printer` with a database, tree, output buffer, indentation state, and edition. `Printer` implements `fmt::Write` so helper macros `w!` and `wln!` can write while respecting indentation.

Important printer helpers include `print_attrs`, `print_attrs_of`, `print_visibility`, `print_fields`, `print_use_tree`, `print_mod_item`, and `print_ast_id`. The printer handles all `ModItemId` variants defined in `item_tree.rs`.

## Control Flow
Printing starts with top-level inner attributes, then a blank line, then each top-level item. Each `print_mod_item` first prints per-item attributes, then pattern-matches the item ID and indexes the `ItemTree` to recover typed item data. Inline modules and extern blocks recursively print children inside an indented block.

Attributes are rendered as `#[...]` or `#![...]`; cfg-disabled attributes also render the stopping cfg expression. Visibilities are printed from `RawVisibilityId`. Macro calls print AST ID, syntax context, `ExpandTo`, and a placeholder invocation. Most bodies and field lists are summarized as `...` or `_` because item trees intentionally omit body detail.

## Dependencies
This file depends on `ItemTree` data types, `DefDatabase` for path/name/attribute display, `span::Edition` and erased AST IDs, and `visibility::RawVisibility`. It does not compute semantic information; it only formats already-lowered item-tree data.

## Integration Points
`ItemTree::pretty_print` delegates to `print_item_tree`. `item_tree/tests.rs` uses this output for expect tests. The VS Code debug item-tree command also relies on this style of compact, stable representation.

## Risks
The printer is a diagnostic/test surface, so small formatting changes can break many expect tests. It must be updated whenever new item-tree variants, visibility kinds, or use-tree forms are added. Because it prints simplified forms, it should not be treated as a source-code round trip. Indentation logic is centralized in `Write::write_str`; changes there affect every nested item.

## Test/Build Signals
The direct signals are the expect tests in `item_tree/tests.rs`. Broader macro expansion or syntax tests may indirectly depend on item-tree debug output when failures are investigated, but the printer itself is mainly validated by those item-tree tests.
