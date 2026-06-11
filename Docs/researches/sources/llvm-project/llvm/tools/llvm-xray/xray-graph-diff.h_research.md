# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-graph-diff.h

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-graph-diff.h`
Purpose: declares `GraphDiffRenderer`, the two-graph merger and DOT exporter.

Important symbols/configuration:
- Fixed arity `N = 2`.
- `EdgeAttribute`/`VertexAttribute` store pointers back to corresponding edge/vertex entries in the two source graphs.
- `GraphT` is `Graph<VertexAttribute, EdgeAttribute, StringRef>`.
- `Factory` takes references to two source graphs and builds the diff graph.

Dependencies/integration:
- Depends directly on `xray-graph.h` and generic `llvm/XRay/Graph.h`.
- Reuses `GraphRenderer::StatType` and `TimeStat`.

Risks:
- Graph keys are `StringRef`; correctness depends on backing string storage in the source graphs staying alive.
- `getGraph()` is non-const-returning-by-value? Here it returns `const GraphT&`, so lifetime is tied to the renderer instance.

Study notes:
- This header is mostly structural; the semantics of color/label computation are all in the `.cpp`.
