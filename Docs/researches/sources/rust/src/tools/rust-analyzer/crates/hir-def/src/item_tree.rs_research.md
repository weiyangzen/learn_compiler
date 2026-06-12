# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_tree.rs

## Purpose
`item_tree.rs` defines rust-analyzer's item-level intermediate representation for `hir-def`. An `ItemTree` is a simplified, per-`HirFileId` item AST used as the main input to name resolution and many item-data queries. It intentionally avoids crate-specific decisions where possible, creating an incremental invalidation barrier so body edits usually do not force recomputation of name resolution.

## Important APIs and Data Structures
`file_item_tree` and `file_item_tree_query` build or return an empty shared `ItemTree` for a file. `block_item_tree_query` builds an item tree for a block expression. `TreeId` identifies either a file item tree or a block item tree and fetches the correct query result.

`ItemTree` contains `top_level` item IDs, `top_attrs`, per-item `attrs`, visibility storage, and two storage maps split into `small_data` and `big_data`. `SmallModItem` holds common compact items like functions, structs, impls, macro calls, and traits; `BigModItem` holds larger items such as `Use`, `Mod`, and `ExternCrate`. Compile-time size assertions protect the representation.

The `mod_items!` macro defines `ModItemId`, `ItemTreeNode` impls, `From<FileAstId<_>>` conversions, and typed `Index` impls. Item structs include `Use`, `UseTree`, `ExternCrate`, `ExternBlock`, `Function`, ADTs, `RawVisibility`, `Const`, `Static`, `Trait`, `Impl`, `TypeAlias`, `Mod`, `MacroCall`, `MacroRules`, and `Macro2`.

`Use::expand` and `UseTree::expand_impl` flatten nested use trees into individual import paths with `ImportKind` (`Plain`, `Glob`, or `TypeOnly`) and alias data.

## Control Flow
`file_item_tree_query` creates a lowering context, parses or expands the file, then dispatches on syntax root kind: source files lower module items and crate-level attributes, macro item roots lower module items, macro statement roots lower item-producing statements, and invalid roots return empty or panic. Empty item trees are represented as `None` and normalized by `file_item_tree` to a static empty tree.

Lowering itself is delegated to `item_tree/lower.rs`. After lowering, the tree is shrunk to fit. Callers use `top_level_items`, typed indexing, `attrs`, `top_level_attrs`, `item_tree_stats`, and `pretty_print` to inspect it.

Use expansion recursively combines prefixes with child paths. It has special handling for `some::path::self` as a type-only import, `super::super` path concatenation, and nested glob imports.

## Dependencies
This file depends on syntax AST types, `hir_expand` file and path infrastructure, `span` AST IDs and syntax contexts, `cfg` options, `base_db::Crate`, salsa tracked queries, and crate-local modules `attrs`, `lower`, and `pretty`. It calls `parse_extra_crate_attrs` for injected crate attributes and `DefDatabase` queries for parsing, expansion, root files, span maps, and block lookup.

## Integration Points
Name resolution consumes item trees as its primary source of declarations, imports, macro calls, and attributes. Signature, data, and attribute queries index back from definition IDs to `ItemTree` nodes. The debug command "rust-analyzer: Debug ItemTree" and `item_tree/tests.rs` use `pretty_print`. Macro expansion integrates through `MacroCall` nodes with `ExpandTo` and syntax context.

## Risks
The representation must mirror source syntax closely enough for name resolution, macro expansion, and attribute macros; premature desugaring can break source mapping or expansion order. `ItemTree` is crate-independent, but crate-level injected attributes and cfg-disabled top attrs introduce crate-sensitive inputs. Use-tree flattening is sensitive to path-kind combinations, especially `self`, `super`, and invalid nested forms. Adding item variants requires updating storage, printing, lowering, and size assumptions.

## Test/Build Signals
`item_tree/tests.rs` checks pretty output for imports, extern blocks, ADTs, modules, macros, and crate attrs. Macro expansion tests validate `MacroCall` item-tree behavior through expansion output. The best build signal is the `hir-def` test suite because many downstream queries depend on `ItemTree` shape.
