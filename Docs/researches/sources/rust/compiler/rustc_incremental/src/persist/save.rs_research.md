# Research: sources/rust/compiler/rustc_incremental/src/persist/save.rs

## Purpose

This file persists incremental compilation state at the end of a successful compiler session. It saves the dependency graph, serializes the on-disk query result cache, writes the work-product index, and removes stale work-product files that are no longer referenced by the current dependency graph.

## Important APIs/Data Structures

Key entry points are `save_dep_graph(tcx)` and `save_work_product_index(sess, dep_graph, new_work_products)`. The work-product index is encoded by `encode_work_product_index`, which converts the `FxIndexMap<WorkProductId, WorkProduct>` into `SerializedWorkProduct` records before calling `rustc_serialize::Encodable`.

## Control Flow

`save_dep_graph` runs under `tcx.dep_graph.with_ignore`, exits when incremental mode is disabled or compilation produced errors, checks dep-graph cleanliness, and then uses `par_join` to rename the staged dep graph while serializing the query cache. Before serializing, it promotes cached green dep-node values and closes the old mmap. `save_work_product_index` writes the new index, then compares previous and new products to delete obsolete files.

## Dependencies

The file depends on `rustc_middle` dep-graph and query cache types, session diagnostics, `rustc_data_structures::sync::par_join`, `file_format::save_in`, path helpers from `persist::fs`, cleanup checks, and work-product deletion helpers.

## Integration Points

It integrates the incremental compilation directory layout with dep-graph persistence and codegen work-product reuse. It also coordinates with `on_disk_cache::OnDiskCache`, `assert_dep_graph`, and `clean::check_clean_annotations`.

## Risks

The code assumes all queries have completed before the cache is dropped; later query execution would read unavailable data. Incorrect path handling can lose incremental state. Stale work-product deletion must not remove newly saved files, which is guarded only by debug assertions.

## Test/Build Signals

No local tests are defined here. Relevant signals are incremental compiler builds, clean-annotation checks, dep-graph assertion failures, diagnostics such as `MoveDepGraph`, and debug assertions around current work-product existence.
