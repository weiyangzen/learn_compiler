# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroSplit.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroSplit.cpp`
- Purpose: main CGSCC coroutine-splitting pass. It converts a normalized coroutine into state-machine pieces, creates resume/destroy/cleanup or continuation functions, updates call graph state, and optionally creates `.noalloc` switch-ABI ramp variants.
- Important symbols: `lowerAwaitSuspend`, `replaceCoroEnd*`, `BaseCloner` method definitions, `SwitchCoroutineSplitter`, `createResumeEntryBlock`, `updateCoroFrame`, `setCoroInfo`, `doSplitCoroutine`, `updateCallGraphAfterCoroutineSplit`, `CoroSplitPass::run`.
- ABI handling: switch ABI gets `.resume`, `.destroy`, `.cleanup`, plus optional `.noalloc`; async and retcon ABIs get one continuation clone per suspend point. Final-suspend handling, swifterror replacement, and frame-pointer derivation are ABI-specific.
- Dependencies: extensive use of `CoroInternal`, `CoroCloner`, call graph and CGSCC update helpers, TTI, inliner utilities, verifier, debug info, CFG rewrites.
- Integration role: orchestrator pass that sits after coroutine normalization/frame construction and before later optimization of split pieces. It also rewrites `llvm.coro.prepare.retcon/async` users and requeues affected SCCs.
- Risks: this file encodes many invariants relied on by the rest of coroutine lowering: final suspend must be last, frame header layout, suspend simplification safety via call scanning, `.noalloc` attribute propagation, and delicate call-graph updates. Errors here can break optimization pipelines as well as IR correctness.
- Study notes: trace the end-to-end order in `doSplitCoroutine`: lower await suspends, simplify suspends, normalize CFG/IR, build frame, replace size/alignment intrinsics, split or no-suspend-handle, salvage debug info, strip ramp-only intrinsics, optionally create `.noalloc`.
