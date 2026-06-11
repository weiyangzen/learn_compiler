# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-graph.h

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-graph.h`
Purpose: declares `GraphRenderer`, the graph-building and statistics engine for XRay traces.

Important symbols/configuration:
- `StatType` selects `COUNT`, `MIN`, `MED`, `PCT90`, `PCT99`, `MAX`, `SUM`.
- `TimeStat` stores the computed aggregate set and has `getString`/`getDouble`.
- `CallStats` stores both `TimeStat` and raw `Timings`.
- `FunctionStats` stores symbol name plus aggregate stats.
- `GraphT` extends `Graph<FunctionStats, CallStats, int32_t>` with global maxima.
- Arithmetic operators on `TimeStat` are defined inline.

Dependencies/integration:
- Uses LLVM graph container, XRay record/trace types, and `ColorHelper`.
- `Factory` packages CLI-derived configuration plus a loaded `Trace`.

Risks:
- `FuncIdHelper` is stored by value here, unlike by-reference in other helpers; that asymmetry matters when comparing ownership patterns.
- Inline `TimeStat` arithmetic performs direct division/multiplication on every field and can divide counts by zero if misused.
- Comments indicate code duplication with `LatencyAccountant`, which matches the implementation.

Study notes:
- The header exposes enough structure to reuse the graph as an analysis substrate beyond DOT emission.
