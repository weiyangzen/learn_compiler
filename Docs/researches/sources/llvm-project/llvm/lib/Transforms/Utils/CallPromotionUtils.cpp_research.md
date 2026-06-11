# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CallPromotionUtils.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CallPromotionUtils.cpp`
- Purpose: utilities for turning indirect calls into guarded direct calls, plus legality checks and signature-fixup logic for call promotion.
- Important symbols: `versionCallSiteWithCond`, `versionCallSite`, `isLegalToPromote`, `promoteCall`, `promoteCallWithIfThenElse`, `promoteCallWithVTableCmp`, `tryPromoteCall`. Supporting helpers repair PHIs for invoke normal/unwind edges and create return-value PHIs/bitcasts.
- Dependencies: relies on IR mutation helpers (`SplitEdge`, `SplitBlockAndInsertIfThenElse`, `SplitBlockAndInsertIfThen`), `TypeMetadataUtils`/vtable lookup, `Loads.h` for available-value search, and contextual profile classes (`PGOContextualProfile`, `CtxProfAnalysis`, `InstrProfCallsite`).
- Integration role: common machinery for ICP-like transforms. It handles both structural CFG versioning and ABI/type adaptation when the promoted callee’s function type differs from the indirect call site.
- Risks: invoke and musttail cases are especially subtle. PHI fixups, unwind edges, cloned returns, and bitcast placement must respect IR invariants. `isLegalToPromote` is conservative around return/argument castability, `byval`/`inalloca`, varargs, musttail rules, and target-feature compatibility.
- Study notes: promotion is split cleanly into two phases: clone/version the call site under a condition, then mutate the cloned branch into a direct call. `tryPromoteCall` is a separate devirtualization-style fast path for stack-allocated objects with recoverable vtable constants.
