# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/MaterializationUtils.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/MaterializationUtils.cpp`
- Purpose: builds per-use DAGs of rematerializable instructions that cross coroutine suspend points, then clones those defs near the resumed use instead of forcing spills into the coroutine frame.
- Important symbols: `RematGraph`/`RematNode` model operand dependencies; `rewriteMaterializableInstructions()` clones in reverse-postorder and patches final uses; `defaultMaterializable()` limits default remat candidates to cheap pure ops like casts, GEPs, binary/cmp/select; `doRematerializations()` discovers suspend-crossing candidates via `SuspendCrossingInfo`.
- Dependencies/integration: depends on `SuspendCrossingInfo::isDefinitionAcrossSuspend`, LLVM graph traversal (`GraphTraits`, `ReversePostOrderTraversal`), and coroutine spill discovery conventions from `SpillUtils.h`; runs as part of coroutine frame construction to reduce frame pressure.
- Risks: constructor/add-node flow is easy to misread because the graph is keyed by the final use while recursively examining operand defs; remat insertion around `AnyCoroSuspendInst` is block-structure-sensitive; PHI handling assumes a single incoming value and erases the PHI after replacement.
- Study notes: the two-phase rewrite is the core correctness trick: clone internal defs first, defer patching the final use until all remats exist to avoid interfering with overlapping rematerialization groups.
