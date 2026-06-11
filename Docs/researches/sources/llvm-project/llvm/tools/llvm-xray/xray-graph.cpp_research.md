# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-graph.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-graph.cpp`
Purpose: implements `llvm-xray graph`, reconstructing a call graph from trace records and exporting it as DOT.

Important symbols/configuration:
- CLI flags for input, keep-going, output, instrumentation map, sibling-call deduction, and edge/vertex label/color fields.
- `GraphRenderer::accountRecord` maps nested call records into edges from caller to callee, with an artificial root vertex `0`.
- `updateStat`, `getStats`, `calculateEdgeStatistics`, `calculateVertexStatistics`, and `normalizeStatistics` compute edge/vertex distributions.
- `exportGraphAsDOT` emits Graphviz syntax and uses square-root normalized color intensity.

Dependencies/integration:
- Depends on `xray-graph.h`, XRay trace loading, instrumentation maps, and the command registry.
- Uses `FuncIdConversionHelper` to name vertices.

Risks:
- Error handling in `Factory::getGraphRenderer` appears inverted: `if (!E) continue;` treats success as falsy only if `Error` follows LLVM’s success convention, then prints stacks and possibly returns on actual errors. It is easy to misread and fragile.
- Timestamp monotonicity is global, not per-thread.
- Sibling-call recovery is duplicated from `xray-account` and explicitly approximate.
- Vertex stats are recomputed by concatenating inbound edge timings, which may duplicate already-stored timing vectors and cost memory.

Study notes:
- The artificial root vertex is central to interpreting top-level calls in emitted DOT graphs.
