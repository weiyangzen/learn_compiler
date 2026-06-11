# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroAnnotationElide.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroAnnotationElide.cpp`
- Purpose: rewrites calls marked `coro_elide_safe` to invoke a `.noalloc` coroutine ramp variant, allocating the callee frame directly in the caller and then inlining the new call.
- Important symbols: `CoroAnnotationElidePass::run`, helpers `getFirstNonAllocaInTheEntryBlock`, `allocateFrameInCaller`, `processCall`; tuning flag `-coro-elide-branch-ratio`.
- Configuration/heuristics: only considers callees that have a sibling function named `<callee>.noalloc`. Requires caller to be a presplit coroutine and callsite to have `Attribute::CoroElideSafe`. Uses `BlockFrequencyAnalysis` and `CoroElideBranchRatio` to reject cold callsites.
- Dependencies: CGSCC infrastructure, `LazyCallGraph`, `CallGraphUpdater`, `InlineFunction`, `OptimizationRemarkEmitter`, block-frequency analysis.
- Integration role: opportunistic caller-side coroutine allocation elision layered on top of split-generated `.noalloc` variants from switch ABI lowering.
- Risks: `processCall` creates a new call/invoke, copies call-site metadata manually, then relies on inlining to make the transformation stick; on inline failure it rolls back the call replacement but leaves the caller-frame alloca in place. The copy of bundle op info is low-level and worth auditing if bundle representation changes.
- Study notes: frame size/alignment are read from the final parameter attributes of `.noalloc`, so correctness depends on `CoroSplit` attaching dereferenceable/align metadata there.
