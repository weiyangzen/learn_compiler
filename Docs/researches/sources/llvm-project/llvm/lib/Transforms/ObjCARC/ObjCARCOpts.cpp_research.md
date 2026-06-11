# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCOpts.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCOpts.cpp`
- Purpose: main function-level Objective-C ARC optimization pass. Visible logic covers local ARC peepholes, retain/release pairing via bidirectional dataflow, weak-operation cleanup, return-value ARC folding, and empty autorelease-pool elimination.
- Important symbols/configuration: `MaxPtrStates` bounds per-block pointer-state tracking; `BBState` stores path counts, top-down/bottom-up `PtrState` maps, and filtered CFG edges; `ObjCARCOpt` owns `ProvenanceAnalysis`, runtime entry-point cache `EP`, metadata cache `MDKindCache`, bundled-RV tracking, and `UsedInThisFunction` bitmask.
- Core flow: `run()` inserts bundled retain/claim RV handling around invokes, runs `OptimizeIndividualCalls`, conditionally runs `OptimizeWeakCalls`, iterates `OptimizeSequences()` while nested RR patterns remain, then `OptimizeReturns` and `OptimizeAutoreleasePools`. `ObjCARCOptPass::run` preserves CFG analyses only when CFG was unchanged.
- Dataflow/integration role: `VisitBottomUp` collects releasable sequences into `Retains`; `VisitTopDown` collects retain-originating sequences into `Releases`; `PerformCodePlacement` reconciles both through `RRInfo`/path counts and materializes moved `retain`/`release` calls with funclet operand bundles when needed.
- Notable visible transforms: `objc_retainAutoreleasedReturnValue` can become `objc_retain`; `objc_autoreleaseReturnValue` can become `objc_autorelease`; dead/inert/null ARC calls are erased; unused `autorelease` may become `release`; weak loads/stores get local redundancy elimination; empty `autoreleasepoolPush`/`Pop` pairs are removed using `MayAutorelease`.
- Risks/study notes: the file is explicitly semantics-hardwired to runtime function names and frontend conventions; correctness depends on metadata (`clang.imprecise_release`), tail-call expectations, operand bundles, and CFG hazard suppression. Path-count overflow falls back conservatively via `0xffffffff`, and pairing is globally disabled once tracked pointer count exceeds `MaxPtrStates`.
