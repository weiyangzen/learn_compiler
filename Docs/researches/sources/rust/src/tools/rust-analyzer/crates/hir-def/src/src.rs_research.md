# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/src.rs

## Purpose

This file contains source-mapping utilities that connect hir-def IDs back to syntax nodes. It provides generic `HasSource` and `HasChildSource` traits plus implementations for imports, generic parameters, lifetimes, and variant fields.

## Important APIs and data structures

- `HasSource` exposes `source` and `ast_ptr` for HIR locations that implement `AstIdLoc`.
- `HasChildSource<ChildId>` maps child IDs to AST child nodes.
- `use_tree_to_ast` and `use_tree_source_map` recover a specific `ast::UseTree` from a lowered `UseId`.
- `HasChildSource` implementations cover `UseId`, `GenericDefId` type/const params, `GenericDefId` lifetime params, and `VariantId` fields.

## Control flow

`HasSource::source` retrieves an AST pointer and resolves it against `db.parse_or_expand(file_id)`. The blanket `AstIdLoc` implementation obtains the pointer from the file's AST ID map. Use-tree source mapping re-lowers the original `use` tree to reproduce the arena mapping. Generic parameter mapping zips lowered generic param IDs with AST params, with a special synthetic `Self` entry for traits. Variant field mapping inspects tuple or record field lists and skips cfg-disabled fields while preserving lowered field indices.

## Dependencies

The file depends on `hir_expand::{AstId, InFile}`, `syntax` AST nodes/pointers, `la_arena`, `either`, generic param queries, `AttrFlags`, `UseId`, `VariantId`, and database parse/expand APIs.

## Integration points

Source mapping is used by diagnostics, IDE features, assists, refactors, and tests that need to locate syntax for semantic IDs. Import source mapping integrates with item-tree lowering. Field and generic child maps must match `signatures.rs` and generic lowering indexes.

## Risks

Several mappings depend on re-lowering or zipping AST iteration with lowered IDs. If lowering starts filtering, synthesizing, or reordering entries differently, source maps can drift. Trait `Self` is synthetic and must stay aligned with `GenericParams`. Cfg filtering in variant fields must match signature lowering exactly or field IDs will point at wrong syntax.

## Test/build signals

Signals come from diagnostics and IDE tests that navigate from semantic IDs to syntax. Within this subset, import/use-tree tests, cfg field/variant behavior, and nameres fixtures with complex use trees indirectly exercise these mappings.
