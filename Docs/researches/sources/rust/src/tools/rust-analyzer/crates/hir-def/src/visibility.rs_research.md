# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/visibility.rs

## Purpose

This file defines resolved HIR visibility and visibility queries. It converts raw AST/item-tree visibility into module, crate, or public visibility and answers whether an item is visible from another module or def map.

## Important APIs and data structures

- `Visibility` has `Module(ModuleId, VisibilityExplicitness)`, `PubCrate(Crate)`, and `Public`.
- `Visibility::resolve` lowers `RawVisibility` through a `Resolver`, failing open to public if resolution fails.
- Visibility checks include `is_visible_from_other_crate`, `is_visible_from`, and `is_visible_from_def_map`.
- Lattice helpers `max` and `min` compute more or less permissive visibility when visibilities are related.
- `VariantFields::field_visibilities` resolves field visibilities.
- `visibility_from_ast` lowers AST visibility using span contexts.
- `assoc_visibility_query` handles functions, consts, and type aliases, including trait item visibility inheritance.

## Control flow

Visibility checking first handles public and pub(crate), then confirms same-crate/module ancestry for module visibility. For block def maps, `is_visible_from_def_map_` adjusts block-root modules to their containing module when needed and can walk from a block def map to parent def maps. `max` and `min` compare module ancestry inside the given def map and return `None` for unrelated module restrictions. Associated trait items use their containing trait's visibility; other associated items use their own AST visibility.

## Dependencies

The file depends on `base_db::Crate`, `hir_expand::InFile`, `syntax::ast`, `DefDatabase`, `DefMap`, resolver construction, `VariantFields`, `HasSource`, item containers, module IDs, raw visibility from item trees, and `ArenaMap`.

## Integration points

Visibility is used by path resolution filtering, import/glob visibility merging, field access checks, associated item visibility, diagnostics, and IDE features. It integrates tightly with `resolver.rs`, `path_resolution.rs`, `signatures.rs`, and item-tree lowering.

## Risks

Visibility fails open in `Visibility::resolve`, so unresolved visibility paths can expose names semantically unless diagnostics handle the error elsewhere. Block def maps require special ancestry logic; calling the wrong def-map query while computing a def map can introduce cycles. `max`/`min` only work for comparable module restrictions and must reject unrelated or cross-block modules.

## Test/build signals

Signals include nameres glob/privacy tests, import visibility tests, field visibility tests, and associated item visibility tests. Within this subset, `tests/globs.rs`, `tests.rs` extern/private import cases, and module-resolution import tests are relevant.
