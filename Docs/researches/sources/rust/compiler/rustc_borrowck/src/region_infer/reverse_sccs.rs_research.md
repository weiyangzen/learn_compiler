# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/reverse_sccs.rs

## Purpose

`reverse_sccs.rs` builds a reversed SCC graph specialized for finding universal-region upper bounds of an SCC. It is used by opaque member constraints and diagnostic region naming to walk from a member SCC toward free regions that must outlive it.

## Important APIs and Data Structures

- `ReverseSccGraph` stores a reversed `VecGraph<ConstraintSccIndex>`.
- `scc_regions` maps an SCC to a range within the sorted `universal_regions` vector.
- `universal_regions` stores all universal `RegionVid`s grouped by SCC.
- `ReverseSccGraph::compute()` constructs the reverse graph and universal-region grouping.
- `upper_bounds()` performs DFS from an SCC and yields deduplicated universal regions reached.

## Control Flow

`compute` asks `ConstraintSccs` for the reversed graph, pairs every universal region with its SCC, sorts those pairs, stores the regions in grouped order, and records a range for each SCC's group. `upper_bounds` depth-first-searches the reversed graph from the input SCC and, for each visited SCC, yields the universal regions assigned to that SCC while filtering duplicates through an `FxIndexSet`.

## Dependencies

This module depends on `ConstraintSccs`, `ConstraintSccIndex`, `UniversalRegions`, `RegionVid`, `VecGraph`, and `rustc_data_structures::graph::depth_first_search`.

## Integration Points

Opaque member constraints use `upper_bounds` to filter candidate captured lifetime arguments: if some universal region must outlive the member SCC, the chosen argument must be outlived by that upper bound. `name_regions_for_member_constraint` also uses the graph to find a named upper bound for diagnostics.

## Risks

Correctness depends on using the reversed SCC graph; using normal direction would find lower bounds instead of upper bounds. The grouped range index assumes the sorted `(SCC, region)` list and range construction stay consistent. Duplicate filtering preserves stable single-yield behavior for regions reachable through multiple graph paths.

## Test and Build Signals

Signals include deterministic upper-bound iteration in opaque member-constraint tests, correct hidden lifetime selection when multiple SCC paths reach the same universal region, and no panics when an SCC has no universal regions. Build signals are type-correct integration with `ConstraintSccs::reverse()` and graph DFS.
