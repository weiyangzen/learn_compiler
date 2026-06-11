# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp`
- Purpose: performs a broad set of memcpy/memmove/memset/store/load optimizations, including folding store sequences to memset, forwarding memcpy sources, call-slot optimization, stack-move optimization, byval/readonly argument forwarding, and memmove-to-memcpy conversion.
- Important symbols/configuration:
  - Hidden flag `enable-memcpyopt-without-libcalls` allows some transforms even when libcalls are unavailable.
  - `MemsetRange` and `MemsetRanges` model mergeable byte ranges for store/memset-to-memset inference.
  - `MemCpyOptPass` methods split responsibility by pattern: `processStore`, `processMemSet`, `processMemCpy`, `processMemMove`, `processByValArgument`, `processImmutArgument`, plus helpers like `performCallSlotOptzn`, `performStackMoveOptzn`, `processMemCpyMemCpyDependence`, `performMemCpyToMemSetOptzn`.
  - Statistics track each optimization class.
- Dependencies/integration:
  - Deeply integrated with `AliasAnalysis`, `MemorySSA`/`MemorySSAUpdater`, `AssumptionCache`, `DominatorTree`, `PostDominatorTree`, `TargetLibraryInfo`, `ValueTracking`, capture tracking, and local simplification utilities.
  - Pass iterates to a fixpoint in `runImpl`, preserving CFG analyses and `MemorySSAAnalysis` on change.
- Core behavior:
  - Rewrites load+store pairs into memcpy/memmove when legal, including hoisting stores upward if needed (`moveUp`).
  - Merges adjacent bytewise stores/memsets into inferred memset calls using range tracking and a profitability heuristic.
  - For memcpy, looks through clobbers with MSSA and AA to forward sources, shrink or remove preceding memsets, convert to memset if source was memset/constant, or eliminate copies of undef contents.
  - Optimizes stack-to-stack moves by proving two allocas can be merged and then replacing one alloca with the other, removing lifetime markers and conservative AA metadata.
  - Rewrites byval and immutable pointer arguments to point directly at memcpy sources when alignment, size, mod/ref, and capture conditions hold.
- Risks:
  - Correctness depends on subtle alias, capture, unwind-visibility, lifetime, and dominance reasoning; many transforms have long precondition chains.
  - MemorySSA maintenance is manual throughout; bad updates would silently corrupt later reasoning.
  - Some transforms intentionally drop alias/TBAA metadata after stack-slot merging, trading precision for safety.
  - Libcall availability gates some rewrites; behavior differs across targets/pipelines.
- Study notes:
  - Read in this order: `iterateOnFunction`, `processStore/processMemCpy/processMemMove`, then the large helpers `performCallSlotOptzn` and `performStackMoveOptzn`.
  - The file is a good example of how modern LLVM scalar transforms combine AA with MemorySSA rather than relying on local scans alone.
