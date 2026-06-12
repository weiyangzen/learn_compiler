# Research: sources/rust/compiler/rustc_middle/src/hir/map.rs

## Purpose

This file implements the `TyCtxt` HIR map API. The old standalone `Map` type has been removed, but this module still hosts methods for retrieving HIR nodes, walking HIR, mapping between definition IDs and HIR IDs, collecting crate/module item partitions, computing crate hashes, and formatting HIR IDs for debugging.

It is the main access layer from middle compiler code into the HIR owned by `hir_crate`.

## Important APIs and Data Structures

- `ParentHirIterator<'tcx>`: walks parent `HirId`s and caches owner nodes to avoid repeated query dependencies.
- `ParentOwnerIterator<'tcx>`: walks enclosing HIR owners and returns `(OwnerId, OwnerNode)`.
- Core `TyCtxt` accessors: `hir_owner_nodes`, `hir_owner_node`, `hir_node`, `hir_node_by_def_id`, `parent_hir_id`, `parent_hir_node`, `hir_body`, `hir_item`, `hir_trait_item`, `hir_impl_item`, `hir_foreign_item`.
- Body and context helpers: `hir_enclosing_body_owner`, `hir_body_owner`, `hir_body_owner_def_id`, `hir_body_owned_by`, `hir_body_owner_kind`, `hir_body_const_context`, `hir_body_owners`.
- Traversal helpers: `hir_walk_toplevel_module`, `hir_walk_attributes`, `hir_visit_all_item_likes_in_crate`, `hir_visit_item_likes_in_module`, module iteration, parent iterators.
- Diagnostic helpers: `hir_id_to_string`, `hir_span`, `hir_span_with_body`, `hir_res_span`, `hir_get_if_cause`, `hir_get_fn_id_for_return_block`.
- Query providers: `provide`, `crate_hash`, `hir_module_items`, `hir_crate_items`, and local provider closures.
- `ItemCollector`: visitor that builds `ModuleItems` lists for crate or module scopes.

## Control Flow

Most accessors start from `hir_crate(())`, `hir_owner_nodes(owner)`, or ID mapping queries and then index into owner-local HIR node tables. Parent traversal uses owner-local parent IDs until it reaches an owner boundary, then resolves the enclosing owner through `hir_owner_parent`.

Crate/module item collection is visitor-driven. `hir_crate_items` first forces delayed owner lowering, walks the top-level module with `ItemCollector`, adds the crate root where needed, and returns `ModuleItems`. `hir_module_items` runs the same collector but does not recurse into nested modules. `ItemCollector` records items, trait items, impl items, foreign items, body owners, opaque types, nested closure/inline-const bodies, delayed lint owners, EII-marked items, and submodules.

`crate_hash` combines the HIR body hash, upstream crate hashes, remapped local source file stable IDs, debugger visualizer contents, incremental owner spans, dependency-tracking hash, stable crate ID, visibility data, and metavar spans into the crate SVH.

## Dependencies

This file depends heavily on `rustc_hir`, `rustc_hir_pretty`, stable hashing utilities, `Svh`, source spans, parallel iteration helpers, resolver outputs, debugger visualizer data, and `TyCtxt` query providers. It also uses the local `nested_filter` module for full visitor recursion.

## Integration Points

Almost every middle/compiler pass that needs HIR uses these `TyCtxt` methods. Query providers registered in `provide` connect the HIR crate data to generated queries such as `local_def_id_to_hir_id`, `opt_hir_owner_nodes`, `hir_owner_parent_q`, `hir_attr_map`, span queries, trait impl maps, and expansion lookup.

## Risks

HIR access must respect query dependency granularity. The code prefers narrower helpers such as `hir_krate_attrs` and cached parent-owner nodes to avoid over-recording dependencies. Delayed owner lowering is subtle: `hir_crate_items` forces all delayed owners and steals/drops AST state, so calling it too early or after cache drop assumptions change can affect memory and query behavior. Span construction is diagnostic-sensitive and must preserve syntax contexts. `crate_hash` must include all metadata-relevant inputs or incremental/reproducible builds can become unsound.

## Test and Build Signals

HIR lowering tests, UI diagnostics, incremental hashing tests, and pretty-printing paths all cover this module. Parallel traversal helpers are exercised by compiler passes over body owners and modules. Crate hash regressions show up in incremental reuse, metadata hash changes, and reproducible build tests.
