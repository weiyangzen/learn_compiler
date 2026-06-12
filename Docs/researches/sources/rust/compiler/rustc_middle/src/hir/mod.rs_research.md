# Research: sources/rust/compiler/rustc_middle/src/hir/mod.rs

## Purpose

This file defines top-level HIR support types owned by `rustc_middle` and registers HIR-related query providers. It contains the crate-level HIR container, module item partition data, hashing helpers for owner nodes, and parent-module utilities.

## Important APIs and Data Structures

- `Crate<'hir>`: stores HIR owners, delayed AST owner IDs, delayed resolver/AST state, and optional whole-HIR hash.
- `Crate::owner`: resolves a `LocalDefId` to `MaybeOwner`, triggering delayed owner lowering if needed.
- `StableHash for Crate`: hashes only `opt_hir_hash`.
- `ModuleItems`: partitioned lists of module/crate items, including submodules, free items, trait/impl/foreign items, opaques, body owners, nested bodies, delayed lint owners, and EII items.
- `ModuleItems` iterator and parallel helper methods: `free_items`, `trait_items`, `impl_items`, `foreign_items`, `owners`, `definitions`, `par_*`.
- `TyCtxt` helpers: `parent_module`, `parent_module_from_def_id`, `is_foreign_item`, `hash_owner_nodes`, `qpath_lang_item`, `qpath_is_lang_item`, and `expr_guaranteed_to_constitute_read_for_never`.
- `Hashes`: optional HIR and attribute hash results.
- `provide`: installs HIR query providers from `map` and local closures.

## Control Flow

`Crate::owner` first checks the already stored owner table. If the requested def ID is delayed, it runs `lower_delayed_owner` through `tcx.ensure_done()` before returning the delayed owner query result. `ModuleItems` methods expose deterministic partitions for serial or parallel passes.

`hash_owner_nodes` is conditional on `tcx.needs_hir_hash()`. When hashing is needed, it stable-hashes the owner node plus out-of-line bodies into one fingerprint, and hashes attributes plus defined opaque types into a second fingerprint. `expr_guaranteed_to_constitute_read_for_never` walks local parent context to classify whether a syntactic place expression is actually read for never-type coercion/divergence decisions.

`provide` connects generated query slots to provider functions from `map.rs` and direct closures for owner lookup, attrs, spans, trait maps, expansion IDs, and resolver-derived data.

## Dependencies

The file depends on HIR data types, AST crate ownership, resolver lowering state, stable hashing, `Steal`, parallel iteration helpers, `SortedMap`, query providers, `TyCtxt`, and span/expansion infrastructure.

## Integration Points

HIR lowering constructs `Crate<'hir>`. Middle passes consume `ModuleItems` for work partitioning. Incremental compilation consumes HIR hashes and crate-level hashes through provider registration. Language item and never-type behavior helpers are used by type checking and diagnostics.

## Risks

Delayed lowering and `Steal` ownership are sensitive: once resolver/AST state is stolen and dropped, later code must not rely on it. `StableHash for Crate` unwraps `opt_hir_hash`, so callers must only hash crates when the hash exists. `ModuleItems` partition semantics matter for pass scheduling; changing inclusion of nested bodies or associated items can silently alter which items passes visit. `expr_guaranteed_to_constitute_read_for_never` encodes fine-grained HIR parent assumptions and can affect diagnostics and coercions.

## Test and Build Signals

Build success validates query provider signatures. HIR lowering tests, type-checking tests for never/place behavior, incremental HIR hashing tests, and pass traversal tests cover behavior. Parallel item-processing passes exercise `ModuleItems` partition consistency.
