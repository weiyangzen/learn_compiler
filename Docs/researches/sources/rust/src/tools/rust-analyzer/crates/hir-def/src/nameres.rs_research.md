# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres.rs

## Purpose

`nameres.rs` is the top-level module for rust-analyzer's early name-resolution and item-level macro-expansion model. It defines `DefMap`, the per-crate or per-block data structure that stores the module tree, visible item scopes, macro expansion side tables, preludes, and diagnostics after module collection and macro expansion reach a fixed point.

## Important APIs and Data Structures

- `DefMap` stores crate identity, optional block context, root module, `ModulesMap`, prelude data, macro-use prelude, derive helper scope, macro-id mapping, diagnostics, and shared crate data.
- `LocalDefMap` holds local-only data such as the extern prelude to reduce invalidation of dependent crate def maps.
- `DefMapCrateData` shares exported derive helpers, proc macro/function mappings, registered tools, unstable feature flags, `no_core`/`no_std`, edition, and recursion limit across crate and block maps.
- `ModuleOrigin`, `ModuleData`, `ModuleSource`, and `ModulesMap` describe where modules come from and how they are indexed.
- Query entry points are `crate_def_map`, tracked `crate_local_def_map`, and tracked `block_def_map`.
- `MacroSubNs`, `macro_styles_from_id`, and `sub_namespace_match` classify macro resolution into bang and attribute/derive sub-namespaces.

## Control Flow

`crate_local_def_map` creates an empty root `DefMap` for the crate root file, then delegates to `collector::collect_defs` to populate modules, imports, macros, diagnostics, and the local extern prelude. `crate_def_map` returns only the external-facing `DefMap` half of that query result.

`block_def_map` looks up the block's parent module, creates a block-root `DefMap` sharing crate-level data with the crate def map, and collects items from the block's `TreeId`. Public methods then expose module iteration, file-to-module lookup, root/parent navigation, feature flags, diagnostics, path-resolution wrappers, and debug dumping.

## Dependencies

This module depends on `base_db::Crate`, `hir_expand` macro/file identifiers, `span` edition and AST ids, `syntax` AST nodes, `ItemScope`, `PerNs`, `Visibility`, `UnstableFeatures`, salsa tracked queries, and submodules `collector`, `path_resolution`, `attr_resolution`, `assoc`, `diagnostics`, `mod_resolution`, and `proc_macro`.

## Integration Points

`DefMap` is consumed by later HIR lowering, expression/body analysis, path resolution, diagnostics, macro expansion tests, and IDE features that need module scopes or source locations. It is also the main bridge between crate graph data, file/module layout, macro call styles, proc macro mappings, and visibility-aware path resolution.

## Risks

Changes to `DefMap` fields can affect salsa invalidation and dependent crate performance. Block def maps must correctly ascend to ancestor maps or nested item resolution will break. Macro sub-namespace matching is only a filter hint for path resolution, so callers must still validate resolved macro kind. `ENABLE_BUILTIN_DERIVE_FAST_PATH` is test-only global state and must remain carefully scoped.

## Test and Build Signals

Signals include successful `hir-def` tests for name resolution, macro expansion, block items, derive helpers, and proc macro mapping. Useful targeted checks are macro expansion tests that call `crate_def_map`, name-resolution dump expectations, and tests covering crate attributes such as recursion limits, `no_core`, `no_std`, and registered tools.
