# Research: sources/rust/compiler/rustc_middle/src/dep_graph/debug.rs

## Purpose

This file provides small debugging filters for dependency graph nodes and edges. The filters let developers select dep graph nodes by string fragments in their debug representation and, in debug builds, trap specific dependency edges.

It is intentionally lightweight and primarily supports diagnostics such as the `RUST_FORBID_DEP_GRAPH_EDGE` environment variable handled in the dep graph core.

## Important APIs and Data Structures

- `DepNodeFilter`: owns a trimmed filter string and tests a `DepNode` by formatting it with `Debug`.
- `DepNodeFilter::accepts_all`: returns true for an empty filter.
- `DepNodeFilter::test`: splits the filter on `&` and requires every trimmed fragment to appear in the formatted dep node.
- `EdgeFilter`: holds independent source and target `DepNodeFilter`s plus an `index_to_node` cache guarded by `Lock<FxHashMap<DepNodeIndex, DepNode>>`.
- `EdgeFilter::new`: parses strings of the form `source -> target`.
- `EdgeFilter::test`: debug-only method that checks both source and target filters.

## Control Flow

A caller constructs `EdgeFilter::new` from user-provided text. If the text contains exactly one `->`, it builds source and target `DepNodeFilter`s; otherwise it returns a boxed error. During dep graph reads in debug builds, the current code can look up the source node by index, compare it with the current target node through `EdgeFilter::test`, and panic when a forbidden edge is created.

## Dependencies

The file depends on `DepNode` and `DepNodeIndex` from the parent dep graph module, `FxHashMap` from `rustc_data_structures`, and `Lock` for synchronized debug state.

## Integration Points

`CurrentDepGraph::new` reads `RUST_FORBID_DEP_GRAPH_EDGE` in debug builds and creates an `EdgeFilter` from this module. `CurrentDepGraph::record_edge` fills the `index_to_node` map, and `DepGraph::read_index` uses the filter to detect forbidden source-to-target edges.

## Risks

The matching semantics are based on `Debug` formatting, so filter stability depends on dep node debug output. The parser is intentionally simple and does not support escaping `->` or `&`. The map is debug-only support state; if records are missing, forbidden-edge detection may panic through map indexing instead of producing a refined diagnostic.

## Test and Build Signals

Debug builds are the meaningful signal because `EdgeFilter::test` and forbidden-edge trapping are compiled behind `debug_assertions`. Manual runs with `RUST_FORBID_DEP_GRAPH_EDGE='a -> b'` can validate behavior. Normal release builds should only need compile coverage for the public filter constructors and `DepNodeFilter`.
