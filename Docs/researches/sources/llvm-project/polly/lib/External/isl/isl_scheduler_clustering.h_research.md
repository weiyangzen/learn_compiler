# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler_clustering.h

## Purpose

`isl_scheduler_clustering.h` declares the scheduler's WCC clustering support. Clustering is used when a weakly connected component contains multiple SCCs and the scheduler may improve proximity by merging selected SCC schedules into larger clusters before finishing the schedule tree.

## Important APIs and Data Structures

The central data structure is `struct isl_clustering`, which tracks:

- `n`: number of SCCs in the original dependence graph.
- `scc`: one extracted `isl_sched_graph` per original SCC, each with its own computed current band.
- `cluster`: merged cluster graphs produced after clustering completes.
- `scc_cluster`: map from SCC index to cluster representative index.
- `scc_node`: temporary counters used while copying partial schedules into cluster graphs.
- `scc_in_merge`: temporary marks for SCCs participating in a candidate merge.

The only declared function is `isl_schedule_node_compute_wcc_clustering`, which takes an `isl_schedule_node` and an `isl_sched_graph`, computes clustered scheduling for a connected component, and returns the updated schedule node.

## Control Flow

The header-level flow is intentionally small: callers from the scheduler pass a connected dependence graph into `isl_schedule_node_compute_wcc_clustering` when the graph has multiple SCCs and whole-component scheduling is not selected. The implementation initializes per-SCC graphs, computes current bands, tries cluster merges, extracts final clusters, and delegates finish-band handling back to the main scheduler.

## Dependencies

The header includes `isl_scheduler.h`, so it inherits the internal scheduler graph/node/edge contract. It also depends on `isl_schedule_node` through the declarations made visible by the scheduler headers and included isl schedule-node APIs in the implementation.

## Integration Points

This file is the explicit boundary between the main scheduler and clustering implementation. `isl_scheduler.c` calls `isl_schedule_node_compute_wcc_clustering` from its connected-component scheduling path. The clustering implementation calls back into scheduler APIs declared in `isl_scheduler.h`, especially subgraph extraction, max-variable computation, WCC band computation, and final band insertion.

## Risks

The `struct isl_clustering` arrays must stay aligned by SCC index. `scc_cluster` uses the first SCC in a cluster as the representative, so stale representative values can corrupt cluster extraction or ordering. The `scc_node` and `scc_in_merge` arrays are temporary state and must be reset before reuse.

Because `struct isl_clustering` stores full `isl_sched_graph` values, its cleanup must mirror scheduler graph ownership rules. Bugs in allocation or partial initialization can leak graph internals unless cleanup handles partially initialized arrays.

## Test and Build Signals

Build signals are straightforward: `isl_scheduler_clustering.c` and `isl_scheduler.c` must agree on `struct isl_clustering` and the exported function signature. Runtime signals come from schedules with multiple SCCs, proximity edges between SCCs, conditional constraints, and options such as maximizing band depth or coincidence. A regression would usually appear as different sequence/set decomposition, missing bands, invalid dependences, or crashes during cluster cleanup.
