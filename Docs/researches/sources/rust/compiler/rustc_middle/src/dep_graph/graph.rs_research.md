# Research: sources/rust/compiler/rustc_middle/src/dep_graph/graph.rs

## Purpose

This file implements the runtime dependency graph used by rustc incremental compilation. It records query/task dependencies in the current session, compares them with a previously serialized graph, colors previous nodes red or green, handles side effects, manages work products, and writes the current graph for future sessions.

It is the main execution layer above `DepNode` identity and below query providers.

## Important APIs and Data Structures

- `DepGraph`: public handle with optional `Arc<DepGraphData>`. When disabled, it still produces virtual `DepNodeIndex` values for profiling.
- `DepGraphData`: owns `CurrentDepGraph`, previous `SerializedDepGraph`, `DepNodeColorMap`, previous work products, and debug loaded-from-disk state.
- `DepNodeIndex`: current-session graph index; special values include `SINGLETON_ZERO_DEPS_ANON_NODE` and `FOREVER_RED_NODE`.
- `QuerySideEffect`: serializable side effects replayed for green queries, currently diagnostics and feature-use records.
- `TaskDepsRef`: TLS dependency-tracking mode: `Allow`, `EvalAlways`, `Ignore`, or `Forbid`.
- `TaskDeps`: per-task read list plus duplicate-detection set.
- `CurrentDepGraph`: current-session encoder, anonymous-node interner, anon ID seed, and debug counters.
- `DepNodeColorMap`: atomic compact mapping from previous serialized indices to red, green current index, or unknown.
- `WorkProduct` and `WorkProductMap`: saved codegen-like artifacts associated with dep graph cleanliness.

## Control Flow

`DepGraph::new` initializes current graph encoding, previous graph access, colors, and two sentinel nodes: a singleton zero-dependency anonymous node and a forever-red node. Normal query execution enters `DepGraph::with_task`, which installs `TaskDepsRef::Allow` unless the query is `eval_always`, executes the query body, hashes the result if requested, and allocates or colors a node through `hash_result_and_alloc_node`.

Reads are recorded by `DepGraph::read_index`, which appends unique dependency edges to the current task. Anonymous tasks compute their dep node identity from the read set; zero and single-read cases are optimized away. `with_feed_task` creates nodes for values injected into the query cache using the caller's current dependency set.

Incremental reuse starts in `try_mark_green`. If a matching dep node exists in the previous graph, `try_mark_previous_green` recursively tries to mark all previous dependencies green. If a dependency cannot be marked recursively, it attempts to force the corresponding query from its dep node. Once dependencies are green, the node is promoted to the current graph. Re-executed nodes are colored green only if their value fingerprint matches the previous fingerprint; otherwise they are red.

At the end of compilation, `exec_cache_promotions` asks green cacheable queries to load values from disk if needed, and `finish_encoding` finalizes the serialized graph.

## Dependencies

This file depends on `SerializedDepGraph` and `GraphEncoder`, `RetainedDepGraph`, `EdgesVec`, `DepNode`, `DepKind`, `WorkProductId`, `StableHashState`, `TyCtxt`, `Session`, `DiagInner`, stable hashing, query profiling, locks, atomics, sharded maps, and tracing instrumentation. In debug builds it also depends on `EdgeFilter`.

## Integration Points

The query engine wraps query execution with `with_task` and records query reads through `read_index`. The incremental on-disk cache uses side-effect encoding, `debug_loaded_from_disk`, and cache promotions. Codegen uses work product lookup. Debug tooling can retain the current graph with `-Zquery-dep-graph` and forbid specific edges through `RUST_FORBID_DEP_GRAPH_EDGE`.

## Risks

Concurrency and coloring races are the highest-risk areas. `DepNodeColorMap::try_set_color` must safely handle multiple threads promoting or re-executing the same previous node. `TaskDepsRef::Forbid` is a critical invariant during query deserialization; allowing query reads there can create non-reproducible graph edges. Anonymous node identities depend on session seeding to avoid cross-session color shadowing. Result hashing must be stable, or green/red decisions become unsound. Side-effect nodes intentionally depend on `FOREVER_RED_NODE`, so replay logic must preserve their special behavior.

## Test and Build Signals

Incremental compilation tests are the main validation signal: clean rebuilds should mark expected nodes green, changed queries red, and replay diagnostics/features correctly. `-Z incremental-verify-ich` checks value fingerprints. Debug builds add unstable-fingerprint assertions and forbidden-edge traps. Query deserialization tests should panic on forbidden reads. Codegen incremental tests validate work product reuse.
