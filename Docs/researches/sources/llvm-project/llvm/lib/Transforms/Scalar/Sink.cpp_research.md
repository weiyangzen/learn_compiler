# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/Sink.cpp

Source group: `group-006685-b3b2c609d841`
Grouped report: `Docs/researches/groups/group-006685-b3b2c609d841_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Sink.cpp`
- Purpose: implements code sinking, moving instructions into later successor blocks so they execute only on paths that need them.
- Important symbols/config:
  - Safety checks: `isSafeToMove`, `IsAcceptableTarget`.
  - Transform core: `SinkInstruction`, `ProcessBlock`, `iterativelySinkInstructions`.
  - Pass frontends: `SinkingPass` and `SinkingLegacyPass`.
  - Stats: `NumSunk`, `NumSinkIter`.
- Dependencies: requires `AliasAnalysis`, `DominatorTree`, and `LoopInfo`; preserves CFG shape.
- Integration role:
  - Walks each block bottom-up, tracks encountered stores, finds the nearest common dominator of all uses, and sinks the instruction there if legality/profitability checks pass.
  - Uses loop structure to avoid sinking across loop boundaries in unsafe/unprofitable ways.
- Risks:
  - Conservative memory model: any potential store/load or store/call interference blocks motion.
  - No critical-edge splitting; many otherwise movable instructions are rejected if the successor has multiple predecessors.
  - Does not attempt intra-block sinking, so live-range shortening is incomplete by design.
  - Explicitly avoids unreachable blocks to prevent pathological iteration on unreachable loops.
- Study notes:
  - The transform is intentionally simple: legality first, then choose a sink target via dominator-tree NCD of all uses.
  - The `Stores` set makes behavior path-sensitive only within the current reverse block walk, not globally.
