# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-graph-diff.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-graph-diff.cpp`
Purpose: implements `llvm-xray graph-diff`, generating DOT for relative differences between two call graphs.

Important symbols/configuration:
- Extensive CLI controls for per-trace `keep-going`, `instr-map`, and `deduce-sibling-calls`, plus shared label/color/truncation/output options.
- `GraphDiffRenderer::Factory::getGraphDiffRenderer` merges two `GraphRenderer::GraphT` instances by symbol-name keys for vertices and symbol-name pairs for edges.
- `statRelDiff` computes `(right / left) - 1.0`.
- `getColor`, `getLabel`, and `getLineWidth` visualize missing items and relative changes.

Dependencies/integration:
- Builds on `xray-graph.h`, `xray-color-helper.h`, and `loadTraceFile`.
- Emits DOT directly; uses `ColorHelper::PiYG` diverging palette for increase/decrease semantics.

Risks:
- `statRelDiff` divides by the left-side statistic without guarding zero.
- Matching by symbol name, not function id/address, can collapse unrelated functions with identical names across binaries.
- Missing-edge/vertex colors rely on out-of-range palette behavior rather than explicit legend metadata.

Study notes:
- The helper `ifSpecified` lets per-trace options inherit shared flags unless explicitly overridden; that is the main CLI policy mechanism here.
