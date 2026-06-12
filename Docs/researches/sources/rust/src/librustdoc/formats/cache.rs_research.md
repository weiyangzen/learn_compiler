# Research: sources/rust/src/librustdoc/formats/cache.rs

## Purpose
This file builds and stores rustdoc's render-time cache over the cleaned crate. The cache records item paths, external locations, trait metadata, implementors, impls per type, primitive locations, search index entries, intra-doc links, inlined items, and orphan implementation data needed after traversal.

## Important APIs/data structures
- `Cache` is the shared render cache. Important maps include `impls`, `paths`, `external_paths`, `exact_paths`, `traits`, `implementors`, `extern_locations`, `primitive_locations`, `intra_doc_links`, and `inlined_items`.
- Private traversal state includes `stack`, `parent_stack`, `stripped_mod`, `orphan_trait_impls`, and `orphan_impl_items`.
- `Cache::new` initializes document-private/hidden flags.
- `Cache::populate` consumes a cleaned crate plus `RenderOptions`, fills external/primitive location data, folds the crate with `CacheBuilder`, and resolves delayed orphan trait impls.
- `CacheBuilder` implements `DocFolder`.
- `OrphanImplItem` stores search-index data for impl children whose parent path was not known yet.
- `ParentStackItem` tracks type or impl parent context while folding.

## Control flow
`populate` moves external traits into the cache, computes external locations from CLI roots and crate metadata, records external crate and primitive paths, then folds the crate. During `fold_item`, the builder tracks stripped modules, removes impls from masked/private dependencies, stores trait docs and implementors, indexes searchable named items, updates path maps, recurses with parent context, and hoards impl blocks into `cache.impls` keyed by implemented type/trait/primitive targets. Orphan trait impls are saved until the trait appears in the cache. Search index generation computes parent relationships, trait parents, impl ids, type info, and handles delayed orphan impl children.

## Dependencies
The file depends on rustc `TyCtxt`, `DefId`, stability data, metadata `CStore`, rustdoc clean types, render `IndexItem`/`IndexItemInfo`, `RenderOptions`, `DocContext`, `DocFolder`, `Impl`, item type classification, and effective visibilities.

## Integration points
`core::run_global_ctxt` calls `Cache::populate` after passes and before ambiguity resolution/rendering. HTML rendering, JSON output, search index serialization, link generation, implementor pages, trait docs, and source-file generation all consume `Cache`. `clean/utils.rs` records external FQNs that complement this cache.

## Risks
Cache construction is order-sensitive. Impl methods defined before their public type path are delayed as orphan impl children, and trait impls for not-yet-known traits are delayed separately. Masked/private dependency filtering must be correct to avoid leaking private impls. Search index parent calculation has special cases for associated items, trait impls, tuple fields, stripped modules, primitives, and re-exports. Duplicating impls is prevented by `impl_ids`; mistakes produce duplicate or missing impl listings.

## Test/build signals
Signals come from rustdoc rendering tests for search, re-exports, impl pages, trait implementors, private/hidden modules, external links, primitive docs, and JSON output. Compile-time exhaustive matches catch many clean AST changes, while UI output tests catch cache-order and search-index regressions.
