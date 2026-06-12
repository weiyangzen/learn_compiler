# Research: sources/llvm-project/polly/lib/External/isl/isl_scheduler_scc.c

## Purpose
This file builds and decomposes a graph of scheduler strongly connected components (SCCs). It converts validity and conditional-validity edges from an `isl_sched_graph` into an SCC-level DAG, removes transitive edges, detects independent components around split points, and inserts schedule tree sequence/set nodes so clusters can be finished in a dependency-respecting order.

## Important APIs and Data Structures
The central structure is `struct isl_scc_graph`, which stores the source schedule graph, clustering metadata, local-to-global SCC mapping in `graph_scc`, component bookkeeping arrays, sorted component order, and forward/reverse `isl_hash_table` edge tables. Public entry points are `isl_scc_graph_from_sched_graph`, `isl_scc_graph_decompose`, `isl_scc_graph_free`, and `isl_scc_graph_dump`. Important local helpers include `isl_scc_graph_find_edge`, `isl_scc_graph_reduce`, `isl_scc_graph_add_reverse_edges`, `isl_scc_graph_sub`, `best_split`, `detect_components`, and `isl_scc_graph_chain`.

## Control Flow
`isl_scc_graph_from_sched_graph` allocates an SCC graph, initializes local SCC indices, adds edges for `isl_edge_validity` and `isl_edge_conditional_validity`, reduces transitive edges, and derives reverse edges. `isl_scc_graph_decompose` chooses a high-degree split SCC unless the graph is a chain. Chain graphs become one sequence whose children are finished bands. Split graphs get a sequence for the before/split/after regions; the before and after regions are further decomposed by component detection and recursive subgraphs, while the split SCC is finished directly.

## Dependencies
The file depends on scheduler internals from `isl_scheduler.h` and `isl_scheduler_clustering.h`, schedule tree APIs from `isl/schedule_node.h`, domain filters from `isl/union_set.h`, hash tables from `isl_hash_private.h`, and stable sorting through `isl_sort.h`. It also calls scheduler helpers such as `isl_sched_graph_extract_scc` and `isl_schedule_node_compute_finish_band`.

## Integration Points
It is used by the scheduler after SCC and clustering analysis to translate dependency structure into schedule tree structure. Its output is an updated `isl_schedule_node` containing sequence and set nodes whose filters are unions of statement domains. The graph uses cluster IDs from `struct isl_clustering`, so the decomposition has to stay consistent with scheduler clustering ownership.

## Risks
Edges are encoded as pointers into `graph_scc`, so subgraph construction and lifetime rules are delicate. The transitive-edge reduction assumes topological SCC order and empty reverse tables during reduction. Component merging is custom union-find-like logic that depends on monotonically decreasing representatives. Error handling frees whole SCC graphs on many paths, so callers must not reuse freed pointers after failure.

## Test/Build Signals
A build signal is successful compilation of Polly's embedded isl with scheduler internals visible. Behavioral signals include scheduler tests that involve validity/conditional-validity dependencies, independent SCC components, chain-only SCC graphs, and schedule tree sequence splicing.
