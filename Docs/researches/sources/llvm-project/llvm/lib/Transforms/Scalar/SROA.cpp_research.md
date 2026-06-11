# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SROA.cpp

Source group: `group-006683-7850363e9c8d`
Grouped report: `Docs/researches/groups/group-006683-7850363e9c8d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SROA.cpp`
Purpose: implements LLVM’s Scalar Replacement of Aggregates pass. It analyzes non-escaping `alloca`s, partitions byte ranges used by loads/stores/mem intrinsics/PHI/select flows, rewrites those ranges into smaller allocas or scalar/vector/integer forms, then promotes promotable allocas to SSA via `PromoteMemToReg`. It also handles debug-info migration during splitting.

Important symbols/configuration:
- `STATISTIC(...)` counters track analysis, partitioning, promotion, speculation, deletion, and vectorization volume.
- `cl::opt<bool> SROASkipMem2Reg` disables the mem2reg phase for debugging/testing.
- `SROA` owns the main workflow: `Worklist`, `DeadInsts`, `PostPromotionWorklist`, `PromotableAllocas`, `SpeculatablePHIs`, `SelectsToRewrite`.
- Core data structures:
  - `Slice`: byte interval plus `Use*` and splittable flag.
  - `AllocaSlices`: builds/sorts slice sets, tracks escaping/read-only escape, dead users/operands, exposes `partitions()`.
  - `Partition`: ephemeral partition view over overlapping slices.
  - `AllocaSliceRewriter`: rewrites one partition to a new alloca/type and may do vector or integer widening rewrites.
  - `AggLoadStoreRewriter`: scalarizes aggregate loads/stores before SROA proper.
- Important helpers:
  - `calculateFragment`, `migrateDebugInfo`, `insertNewDbgInst`, `createOrReplaceFragment`: preserve/retarget `dbg.assign`, `dbg.declare`, `dbg.value`, fragments, DIAssignID metadata.
  - `isSafePHIToSpeculate`, `speculatePHINodeLoads`, `isSafeSelectToSpeculate`, `rewriteSelectInstMemOps`: convert pointer PHI/select users into value PHI/select forms to unblock promotion.
  - `isVectorPromotionViable`, `isIntegerWideningViable`, `selectPartitionType`: decide whether a partition should become a vector, widened integer, original subtype, legal integer, or fallback byte array.
  - `presplitLoadsAndStores`: proactively splits integer load/store transfer patterns before partition rewriting.

Dependencies and integration role:
- Heavy IR/analysis coupling: `DataLayout`, `IRBuilder`, `DominatorTree`, `DomTreeUpdater`, `AssumptionCache`, `ValueTracking`, `PromoteMemToReg`, `SSAUpdater`, debug metadata APIs, mem intrinsic handling.
- Operates as a function transform (`SROAPass::run`) and legacy `FunctionPass` (`SROALegacyPass`), preserving CFG analyses only when CFG was not modified.
- Uses `PreserveCFG` / `ModifyCFG` behavior: select rewriting may either require speculation only or allow CFG splitting via `SplitBlockAndInsertIfThen/Else`.

Risks:
- This file is correctness-sensitive around byte offsets, endianness, scalable sizes, alignment, atomic/volatile semantics, and address-space conversions.
- Debug-info migration is intricate; fragment/bit-extract recomputation can intentionally drop locations when expressions become invalid.
- Promotion profitability depends on many local predicates; small changes to slice classification or speculation safety can cause broad behavioral regressions.
- There is explicit fallback/abort logic for unknown offsets, escaping pointers, scalable vectors without `vscale`, catchswitch PHIs, unsupported intrinsics, and mismatched pre-split load/store shapes.

Study notes:
- Read the pipeline in order: `runSROA` -> `runOnAlloca` -> `AggLoadStoreRewriter` -> `AllocaSlices`/`SliceBuilder` -> `presplitLoadsAndStores` -> `splitAlloca` -> `rewritePartition` -> promotion/speculation -> `deleteDeadInstructions`.
- The main conceptual model is “byte-range slicing” first, “type selection + rewrite” second, “SSA promotion/speculation” third.
- The most unusual implementation areas are: partition iterator logic, vector/integer viability checks, and debug-info fragment migration.
