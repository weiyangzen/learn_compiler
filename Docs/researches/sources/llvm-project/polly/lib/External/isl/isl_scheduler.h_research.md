# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler.h

## Purpose

`isl_scheduler.h` declares the internal data structures and cross-file helper APIs for isl schedule construction. It is the shared contract between the main scheduler implementation and clustering/SCC helpers. The header models the dependence graph, its nodes and edges, and exposes functions for graph initialization, SCC extraction, subgraph extraction, band computation, and final band integration.

## Important APIs and Data Structures

`struct isl_sched_node` represents one statement/domain node during schedule construction. Important fields include:

- `space`, `nvar`, and `nparam` for original domain shape and parameter handling.
- `compressed`, `hull`, `compress`, and `decompress` for variable compression when domains contain affine equalities.
- `sched` and `sched_map` for the current partial schedule in matrix and map form.
- `rank`, `indep`, and `vmap` for independence tracking and basis changes.
- `start` for the node's coefficient offset in the scheduler LP.
- `scc` and `cluster` for component and clustering membership.
- `coincident` for per-row coincidence metadata.
- `sizes`, `bounds`, and `max` for coalescing and coefficient-limit handling.

`struct isl_sched_edge` represents one dependence relation between scheduler nodes. Important fields include:

- `map` for the source-to-sink dependence.
- `tagged_condition` and `tagged_validity` for condition and conditional-validity constraints.
- `src` and `dst` node pointers.
- `types` as a bit vector of `enum isl_edge_type`.
- `start` and `end` for LP inequality ranges corresponding to validity constraints.
- `no_merge` and `weight` for clustering heuristics.

`struct isl_sched_graph` stores the entire scheduling graph. It owns node and edge arrays, edge/node hash tables, coefficient-dual caches, SCC ordering, LP state, non-triviality regions, current band counters, and clustering weight state.

Exported helper APIs include edge type predicates, graph initialization/freeing, node lookup, component detection, SCC extraction, subgraph extraction, max-variable computation, WCC band construction, and `isl_schedule_node_compute_finish_band`.

## Control Flow

This header describes the scheduler's shared state transitions. A caller initializes an `isl_sched_graph` from `isl_schedule_constraints`, computes connected components, computes or refines a schedule band, then either inserts the band into an `isl_schedule_node` or decomposes the graph into subgraphs.

The graph fields `n_row`, `n_total_row`, and `band_start` track current band construction. During scheduling, node schedules grow row by row. Edges are narrowed as rows carry dependences. SCC and clustering metadata controls whether scheduling continues as one graph, splits into components, or attempts cluster merges.

## Dependencies

The header depends on isl core types and internal support:

- Public isl type headers for affine expressions, maps, sets, spaces, values, vectors, matrices, IDs, hashes, and union maps.
- `isl_schedule_constraints.h` for scheduler inputs.
- `isl_tab.h` for LP/non-triviality support.

It is included by `isl_scheduler.c` and `isl_scheduler_clustering.c`, making it the boundary for shared scheduler internals.

## Integration Points

`isl_sched_graph_init` integrates external schedule constraints into the internal graph representation. `isl_schedule_node_compute_wcc_band` and `isl_schedule_node_compute_finish_band` are key integration points used both by the whole-component scheduler and by clustering. `isl_sched_graph_extract_sub_graph` allows recursive scheduling of SCCs, WCCs, and clusters while preserving shared schedule metadata.

The node and edge lookup tables integrate with dependence extraction and clustering transformations. The coefficient caches integrate with LP construction, avoiding repeated dual computations for the same maps.

## Risks

The structures contain many shared pointers and ownership-sensitive fields. Subgraphs share `coincident` arrays with the root graph, so freeing rules differ depending on `graph->root`. Incorrect root handling can cause double frees or leaks.

Compressed domains add another risk: some fields live in original spaces while schedules may be built in compressed spaces, and APIs must compose `compress`/`decompress` correctly. Edge table consistency is also delicate because one edge may be referenced from multiple type-specific hash tables.

LP offsets such as `start`, `node_*_coef_offset`, and edge `start`/`end` ranges are implicit contracts between this header and `isl_scheduler.c`; any layout change has broad impact.

## Test and Build Signals

Compile-time signals include successful builds of scheduler, clustering, and SCC decomposition code against this internal contract. Runtime signals include schedule-constraint tests that exercise validity, proximity, coincidence, conditional validity, compressed domains, SCC splitting, and clustering. Memory-checking tests are important because graph/subgraph ownership is non-trivial.
