# Research: sources/llvm-project/llvm/lib/Transforms/Utils/UnifyLoopExits.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/UnifyLoopExits.cpp`
Purpose: rewrites natural loops so each loop exits through one synthesized block.

Important symbols/configuration:
- Hidden CLI `MaxBooleansInControlFlowHub` caps how many outgoing blocks a boolean-encoded `ControlFlowHub` may represent.
- Legacy and new-PM pass wrappers preserve `LoopInfo` and `DominatorTree` when successful.
- `restoreSSA` repairs dominance after exit merging by inserting PHIs in the unified exit for defs inside the loop used outside it; missing incoming defs become `PoisonValue`.
- `unifyLoopExits`:
  - collects exiting blocks,
  - uses `ControlFlowHub` to redirect exits,
  - special-cases `CallBrInst` by splitting edges with `SplitCallBrEdge`,
  - restores SSA,
  - updates/verifies DT/LI,
  - adds guard blocks and certain split `callbr` targets to the parent loop.
- `runImpl` processes loops in preorder.

Dependencies:
- `LoopInfo`, `DominatorTree`, `DomTreeUpdater`.
- `ControlFlowHub` and `BasicBlockUtils`.
- Debug-only verification hooks.

Integration role:
- CFG normalization for loop optimizations that benefit from single-exit loop structure.

Risks:
- Hard assertion for unsupported terminators other than unconditional/conditional branch and `callbr`.
- SSA repair uses poison on newly reachable paths; correct but can expose poison-sensitive downstream behavior.
- Loop membership repair depends on parent-loop handling for newly created blocks.

Study notes:
- The key subtlety is not the hub creation but post-transform SSA restoration.
- `ExitingBlocks` is reused later for PHI incoming blocks, which is why `callbr` handling rewrites entries in that vector.
