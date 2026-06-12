# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler_clustering.c

## Purpose

`isl_scheduler_clustering.c` implements incremental SCC clustering for isl's scheduler. It is used for a connected dependence graph with multiple SCCs when the scheduler chooses not to schedule the whole component directly. The file first computes a band for each SCC, then tries to merge SCC clusters along proximity edges when doing so preserves validity ordering and improves proximity without reducing required scheduling quality.

## Important APIs and Data Structures

The file implements `isl_schedule_node_compute_wcc_clustering`, declared in `isl_scheduler_clustering.h`.

It operates on `struct isl_clustering`:

- `scc` holds per-SCC subgraphs.
- `cluster` holds extracted merged clusters after the merge loop.
- `scc_cluster` maps each SCC to its current representative.
- `scc_in_merge` marks SCCs involved in a candidate merge.
- `scc_node` helps transfer partial schedules from SCC graphs into cluster graphs.

Important helpers include:

- `clustering_init` and `clustering_free` for lifecycle management.
- `find_proximity` to select the best merge candidate based on proximity edge weight and cluster distance.
- `mark_merge_sccs` and `cluster_follows` to include intermediate SCCs required by validity constraints.
- `init_merge_graph`, `collect_domain`, `collect_cluster_map`, and `collect_constraints` to build a temporary scheduling problem over cluster-band dimensions.
- `try_merge`, `ok_to_merge`, `ok_to_merge_proximity`, and `ok_to_merge_coincident` to decide if a candidate merge is acceptable.
- `merge`, `transform`, and `node_transformation` to apply the merge schedule to each SCC's current band.
- `extract_clusters`, `copy_partial`, and `finish_bands_clustering` to produce final cluster graphs and integrate them into the schedule tree.
- `compute_weights` to score proximity edges by how many remaining schedule dimensions can be aligned.

## Control Flow

The top-level function `isl_schedule_node_compute_wcc_clustering` obtains the isl context, initializes clustering from the input graph, computes proximity weights, then repeatedly selects a merge candidate with `find_proximity`. For each candidate, `merge_clusters_along_edge` marks all SCCs that must be merged together, checks for prior `no_merge` or postponed edges, and calls `try_merge`.

`try_merge` constructs a temporary `merge_graph` whose nodes are cluster-band coordinate spaces. It translates original constraints through a cluster map, computes `maxvar`, adjusts it for remaining schedule slack, computes a WCC band for the merge graph, and accepts the merge only if the resulting band is non-empty, respects depth/coincidence options, and yields bounded proximity distances for at least one relevant edge.

When a merge is accepted, `merge` applies the temporary cluster schedule to each participating SCC's current band with `transform`, updates row counts, and rewrites `scc_cluster` so all involved SCCs share one representative. The outer loop continues until no usable proximity edge remains.

After merging, `extract_clusters` builds real cluster subgraphs, transfers SCC partial schedules, topologically reorders merged clusters if needed, and `finish_bands_clustering` calls back into `isl_schedule_node_compute_finish_band` for each cluster, using sequence/set decomposition for multiple clusters.

## Dependencies

The file includes internal map/matrix/scheduler/SCC/Tarjan utilities and public schedule-node/union-set/id headers:

- `isl_map_private.h`
- `isl_mat_private.h`
- `isl_scheduler_clustering.h`
- `isl_scheduler_scc.h`
- `isl_seq.h`
- `isl_tarjan.h`
- `<isl/id.h>`
- `<isl/schedule_node.h>`
- `<isl/union_set.h>`

It depends heavily on scheduler APIs from `isl_scheduler.h`, including subgraph extraction, graph free/init, max-variable computation, WCC band computation, edge predicates, and partial schedule extraction.

## Integration Points

The main scheduler calls this file from `compute_schedule_wcc` when the component has more than one SCC and whole-component scheduling is not requested. The clustering code calls back into the main scheduler to compute per-SCC bands and temporary merge bands, and later to finish each extracted cluster.

`isl_scheduler_scc.h` integration appears in `finish_bands_decompose`, where an SCC graph is built from the clustered scheduler graph and decomposed into schedule-tree sequence/set structure. Tarjan integration is used both to mark SCCs that must be merged and to re-detect ordering after clusters are formed.

## Risks

The merge heuristic is complex and option-sensitive. It can reject useful merges if weights, bounded-distance checks, or slack adjustments are too conservative, or accept harmful merges if singular dimensions and postponed negative weights are mishandled.

Correctness depends on preserving validity ordering while merging along proximity edges. `mark_merge_sccs` deliberately includes intermediate SCCs to avoid invalid partial merges; errors here can produce invalid schedules.

Schedule transformation is dimension-sensitive. `cluster_space`, `collect_cluster_map`, `extract_node_transformation`, and `node_transformation` must agree on tuple IDs, band dimensions, constants, parameters, and row ranges. Any mismatch can silently produce invalid maps or crash in isl assertions.

State mutation risks include stale `no_merge`/negative weights, unreset `scc_in_merge`, shared `coincident` arrays from subgraphs, and partially initialized graph cleanup on error paths.

## Test and Build Signals

Useful runtime signals include scheduler tests with multiple SCCs, proximity-only edges between SCCs, validity edges that force intermediate clusters, conditional constraints, and options for maximizing coincidence or band depth. Expected failures would include invalid schedules, missed opportunities to merge, excessive sequence nodes, reduced coincident dimensions, or memory errors during cleanup.

Build signals include successful compilation against `isl_scheduler.h` and `isl_scheduler_scc.h`. Since many helpers are static, integration problems often surface only through scheduler behavior rather than link errors.
