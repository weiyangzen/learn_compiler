# Research: sources/llvm-project/llvm/lib/Transforms/Utils/FixIrreducible.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/FixIrreducible.cpp`
- Purpose: converts irreducible SCCs in CFGs into natural loops by routing entries/backedges through newly created guard/header blocks.
- Important symbols: legacy `FixIrreducible` `FunctionPass`, new-PM `FixIrreduciblePass`, core helper `fixIrreducible`, loop repair helpers `updateLoopInfo` and `reconnectChildLoops`.
- Dependencies/configuration: uses `CycleAnalysis/CycleInfo`, `DominatorTree` via `DomTreeUpdater`, optional `LoopInfo`, and `ControlFlowHub`/`SplitCallBrEdge` from CFG utilities. `DEBUG_TYPE` is `fix-irreducible`.
- Integration role: normalizes problematic CFG structure so later loop- and dominator-based passes can reason about formerly irreducible control flow. Preserves/upgrades `CycleAnalysis`, `LoopAnalysis`, and `DominatorTreeAnalysis`.
- Risks/limits: explicitly cannot handle `switch` or `indirectbr`; `callbr` needs edge splitting shims; loop hierarchy maintenance is delicate, especially when an old cycle header was also a loop header and must be subsumed.
- Study notes: the transform redirects internal edges to the cycle header plus all external incoming edges, finalizes a `ControlFlowHub`, then mutates `CycleInfo`/`LoopInfo` to treat the first guard block as the new loop header.
