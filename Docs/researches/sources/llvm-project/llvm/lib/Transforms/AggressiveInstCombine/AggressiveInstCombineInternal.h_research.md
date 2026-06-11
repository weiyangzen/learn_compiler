# Research: sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombineInternal.h

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombineInternal.h`
- Purpose: internal declaration header for the truncate-expression subpass used by aggressive instcombine.
- Important symbols: class `TruncInstCombine`, nested `Info` struct, `Worklist`, `InstInfoMap`, and methods such as `buildTruncExpressionGraph`, `getMinBitWidth`, `getBestTruncatedType`, `getReducedOperand`, `ReduceExpressionGraph`.
- Dependencies: `MapVector`, `SmallVector`, `ValueTracking`, `KnownBits`, plus forward declarations for analyses and IR classes.
- Integration role: separates the trunc-graph reduction machinery from the main pattern file while keeping it internal to this library.
- Risks: the optimization explicitly depends on dominance, known-bits reasoning, and “no extra users outside the graph” constraints; mis-modeling any of those would duplicate work or miscompile loops/PHIs.
- Study notes: read this before `TruncInstCombine.cpp`; it defines the graph-based reduction model and the meaning of `ValidBitWidth`, `MinBitWidth`, and `NewValue`.
