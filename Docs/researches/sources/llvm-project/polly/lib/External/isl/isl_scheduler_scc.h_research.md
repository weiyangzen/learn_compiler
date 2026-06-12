# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler_scc.h

## Purpose
This header exposes the SCC graph decomposition interface used by the scheduler. It keeps `struct isl_scc_graph` opaque and declares the operations needed to build, decompose, debug, and free the SCC-level graph.

## Important APIs and Data Structures
The only data structure named here is opaque `struct isl_scc_graph`. The declared APIs are `isl_scc_graph_from_sched_graph`, `isl_scc_graph_decompose`, `isl_scc_graph_free`, and `isl_scc_graph_dump`. The build function accepts an `isl_ctx`, an `isl_sched_graph`, and an `isl_clustering`; the decomposition function consumes an SCC graph plus a schedule node and returns an updated `isl_schedule_node`.

## Control Flow
Callers first construct the SCC graph from an existing scheduler graph and clustering object. They then pass it to `isl_scc_graph_decompose` to insert schedule tree structure and finish per-cluster bands. Finally, they release graph storage with `isl_scc_graph_free`; debug callers may inspect it with `isl_scc_graph_dump`.

## Dependencies
The header includes `isl/ctx.h`, `isl_scheduler.h`, and `isl_scheduler_clustering.h`. It relies on `isl_schedule_node` annotations and ownership macros being available through those scheduler headers.

## Integration Points
This is an internal scheduler boundary. It hides the graph representation from scheduler callers while allowing SCC decomposition to be implemented in `isl_scheduler_scc.c`.

## Risks
The opaque type means ownership discipline is entirely API-based. Misusing the returned graph after `isl_scc_graph_decompose` failure or forgetting `isl_scc_graph_free` would leak scheduler-side allocations. The header also couples directly to internal scheduler/clustering structures, so it is not a public isl API.

## Test/Build Signals
The main build signal is that scheduler translation units including this header can see `struct isl_sched_graph`, `struct isl_clustering`, and `isl_schedule_node`. Runtime signals come from scheduler tests that require SCC decomposition.
