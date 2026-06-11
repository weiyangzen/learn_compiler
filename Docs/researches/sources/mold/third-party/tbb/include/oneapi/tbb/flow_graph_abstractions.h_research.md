# Research: sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph_abstractions.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph_abstractions.h`

Purpose: minimal abstraction layer for external asynchronous producers feeding a flow graph.

Important symbols/configuration:
- `graph_proxy`: abstract interface with `reserve_wait()` and `release_wait()` so external work can extend graph lifetime.
- `receiver_gateway<Input>`: extends `graph_proxy` with `try_put(const input_type&)` for submitting external results/signals.

Dependencies/integration:
- Used by `async_node` in `flow_graph.h`; the node’s gateway implementation calls graph wait reservation/release and forwards produced output.
- No build-time feature macros here beyond the include guard.

Risks:
- Lifetime correctness is delegated entirely to implementations. A user/implementation that calls `reserve_wait()` without a matching `release_wait()` can keep the graph from completing.
- Interface is pure virtual and intentionally tiny; no thread-safety guarantees are expressed in this header.

Study notes:
- This header is API surface only; behavior lives in concrete implementations like `async_node::receiver_gateway_impl`.
- Useful to read alongside `async_node` rather than in isolation.
