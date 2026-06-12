# Research: sources/llvm-project/polly/lib/Transform/CodePreparation.cpp

## Purpose

`CodePreparation.cpp` implements a small pre-SCoP-detection transform that splits a function entry block when needed so generated code has a clean place for allocas.

## Important APIs and Data Structures

- `polly::runCodePreparation(Function &F, DominatorTree *DT, LoopInfo *LI, RegionInfo *RI)` is the exported entry point.
- `runCodePreprationImpl` performs the actual entry-block inspection and split.
- It relies on `splitEntryBlockForAlloca` from `ScopHelper.cpp`.

## Control Flow

The pass scans the function entry block until the first non-alloca instruction. If that instruction is already an unconditional branch, no split is needed and the function is unchanged. Otherwise, it splits the entry block at that point and updates the supplied dominance, loop, and region analyses through the helper.

## Dependencies

The file depends on Polly `CodePreparation.h`, `ScopHelper.h`, and LLVM dominance, dominance-frontier, loop, region, and scalar-evolution analysis headers. In practice the transformation itself only needs the function entry block and the analysis pointers used by `splitEntryBlockForAlloca`.

## Integration Points

The pass is intended to run before SCoP detection and before code generation assumptions about entry-block alloca placement matter. It delegates analysis-preserving CFG mutation to the support helper rather than manually editing `RegionInfo`.

## Risks

Splitting the entry block is simple but analysis-sensitive; stale dominator, loop, or region information would affect later detection. The early return relies on `UncondBrInst` being the marker for an already-prepared entry block. The internal helper name is misspelled as `runCodePreprationImpl`, which is harmless locally but easy to copy incorrectly.

## Test and Build Signals

Tests should include functions with only allocas before a branch, functions with ordinary instructions after allocas, and cases where region and loop analyses are present. The primary signal is changed versus unchanged return value and valid IR after the split.
