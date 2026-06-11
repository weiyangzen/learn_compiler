# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_trace_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_trace_impl.h`
- Purpose: profiling/instrumentation layer for flow-graph entities, edges, bodies, and async events, primarily via Intel ITT hooks.
- Important symbols: `CODEPTR()` optionally captures return addresses; `fgt_*` helpers annotate graph/node creation, ports, descriptions, body execution, edges, composite-node aliasing, async reserve/commit, and reserve/release wait regions; tuple helpers register or alias multiple input/output ports.
- Configuration/hooks: behavior is almost entirely gated by `TBB_USE_PROFILING_TOOLS`. `__TBB_FLOW_TRACE_CODEPTR` controls whether code addresses are registered. There is compiler-specific return-address handling for MSVC and GCC.
- Dependencies: `profiling.h`, ITT domain constants like `FLOW_NODE`/`FLOW_GRAPH`, `register_node_addr`, metadata APIs, and the `sender`/`receiver` templates.
- Integration role: non-functional support layer used throughout flow-graph node construction/execution to make graphs visible to external profilers and tracing tools without affecting core logic when disabled.
- Risks: when profiling is enabled, this file injects extra side effects and address capture into node setup and body execution. When disabled, everything compiles to no-ops, so debugging behavior differences may appear only in instrumented builds.
