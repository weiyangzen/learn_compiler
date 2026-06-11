# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/FlattenCFGPass.cpp

Source group: `group-006672-98599e678f8f`
Grouped report: `Docs/researches/groups/group-006672-98599e678f8f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/FlattenCFGPass.cpp`
- Purpose: thin pass wrapper that repeatedly invokes `FlattenCFG` on each basic block until no more local CFG simplifications apply, then removes unreachable blocks.
- Important symbols/config: `iterativelyFlattenCFG()` snapshots blocks with `WeakVH` to survive block erasure during flattening; both `FlattenCFGLegacyPass` and `FlattenCFGPass` loop until convergence and call `removeUnreachableBlocks()`.
- Dependencies: requires `AliasAnalysis` because `FlattenCFG` needs AA context; otherwise this file mostly delegates to utilities declared elsewhere (`FlattenCFG`, `removeUnreachableBlocks`).
- Integration role: pass-manager plumbing for the CFG-flattening transform in both legacy and new PM forms. New PM returns `none()` on change because the repeated structural rewrites invalidate analyses broadly.
- Risks: most transform logic is not here, so this file’s main correctness concern is safe iteration over mutating CFG; that is why it stores block handles instead of raw iterators. Repeated flattening plus unreachable-block cleanup means later passes may see large structural changes from a small wrapper.
- Study notes: this file is orchestration, not algorithm. The substantive flattening heuristics live in `FlattenCFG(...)`, which is not shown here.
