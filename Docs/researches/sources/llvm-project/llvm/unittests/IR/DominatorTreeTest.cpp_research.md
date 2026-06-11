# Research: sources/llvm-project/llvm/unittests/IR/DominatorTreeTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DominatorTreeTest.cpp`
Purpose: comprehensive dominator/postdominator API regression suite covering dominance semantics on reachable/unreachable code, PHIs, edge domination, incremental edge insertion/deletion, IDF determinism, and special terminators like `callbr`.

Important symbols/configuration: helpers `runWithDomTree` and `makeLLVMModule`; APIs under test include `dominates`, `properlyDominates`, `isReachableFromEntry`, `getDescendants`, `updateDFSNumbers`, `recalculate`, `setNewRoot`, `insertEdge`, `deleteEdge`, `compare`; `ForwardIDFCalculator`; `BasicBlockEdge`; incremental CFG editing via `CFGBuilder`.

Dependencies: asm parser, dominator/postdominator analyses, iterated dominance frontier, CFGBuilder helper, LLVM IR instruction classes like `SwitchInst`, `CondBrInst`, `CallBrInst`.

Integration role: this file defines much of the expected public behavior of dominance queries, especially tricky cases involving unreachable blocks, invoke exceptional edges, PHIs, duplicated switch successors, and PDT roots when edges disappear.

Risks: some expectations are non-intuitive, especially “anything dominates unreachable” for instruction queries and PHI mutual dominance within the same block. Incremental edit tests assume verifier-equivalent results compared with full recomputation. There is also manual CFG surgery (`eraseFromParent`, replacing terminators) that can easily invalidate assumptions if surrounding APIs change.

Study notes: `Unreachable` is the densest semantic test; `DeletingEdgesIntroducesUnreachables` and the infinite-loop variants explain PDT root behavior; `IDFDeterminismTest` captures output ordering guarantees, which are often easy to overlook.
