# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/SuspendCrossingInfo.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/SuspendCrossingInfo.cpp`
- Purpose: precomputes block-level dataflow so coroutine passes can cheaply ask whether a path from block/value definition to use crosses a suspend point.
- Important symbols: `SuspendCrossingInfo::BlockData` stores `Consumes`, `Kills`, `AlwaysKill`, `NeverKill`, `KillLoop`, `Changed`; `hasPathCrossingSuspendPoint()` and `hasPathOrLoopCrossingSuspendPoint()` are the public queries; `computeBlockData<Initialize>()` is the forward dataflow engine.
- Dependencies/integration: constructed from normalized coroutine suspend/end blocks; used by rematerialization and spill collection to decide whether values must be recreated or stored in the frame.
- Risks: explicitly invalidated by CFG mutations because it indexes blocks through a stable mapping; correctness depends on normalization assumptions that `coro.suspend` and `coro.end` live in their own tiny blocks.
- Study notes: `AlwaysKill` marks suspend/save barriers, `NeverKill` marks `coro.end`, and `KillLoop` preserves the special case where returning to the same block still implies a suspend-crossing loop.
