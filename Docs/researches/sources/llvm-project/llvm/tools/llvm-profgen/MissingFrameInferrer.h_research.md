# Research: sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.h

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.h`
Purpose: declares the tail-call-based missing-frame inference engine.

Important symbols/configuration:
- Public API: constructor, `initialize`, `inferMissingFrames(Context, NewContext)`.
- Internal graph state:
  - `CallEdges`, `TailCallEdges` at instruction-address level.
  - `CallEdgesF`, `TailCallEdgesF`, `FuncToTailCallMap`, `TailCallTargetFuncs` at function level.
  - caches: `UniquePaths`, `NonUniquePaths`.
- `CallerCalleePair` + `PairHash` key cached path lookups.

Dependencies:
- Includes `PerfReader.h` for `ContextSampleCounterMap`, LLVM containers/stats.

Integration role:
- Encapsulates a graph-search subsystem used by profgen when reconstructing more complete call contexts.

Risks:
- Uses raw `BinaryFunction *` keys in hash maps/sets; lifetime stability must be guaranteed externally.
- Header comments note some naming/typo issues, but semantics are still clear.

Study notes:
- This header is useful for understanding the exact cached state and the distinction between address-level and function-level edge maps.
