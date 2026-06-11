# Research: sources/llvm-project/llvm/lib/Transforms/Utils/GuardUtils.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/GuardUtils.cpp`
- Purpose: utilities for turning implicit guards into explicit control flow and for manipulating widenable branches while preserving their recognizable pattern.
- Important symbols/configuration: CLI knob `guards-predicate-pass-branch-weight`; APIs `makeGuardControlFlowExplicit`, `widenWidenableBranch`, `setWidenableBranchCond`.
- Dependencies: `Analysis/GuardUtils` helpers such as `isWidenableBranch` and `parseWidenableBranch`, IR building utilities, `MDBuilder`, `SplitBlockAndInsertIfThen`, operand bundles, and guard/deopt intrinsics.
- Integration role: bridges guard intrinsics and regular CFG form, useful for passes that prefer explicit branches/deopt blocks but still need widenable-condition semantics.
- Risks/limits: correctness depends on preserving the branch shape expected by `parseWidenableBranch`; explicit-control-flow conversion rewrites metadata, successors, and return structure based on deopt intrinsic return type.
- Study notes: `makeGuardControlFlowExplicit` splits the block, swaps successors because the helper emits opposite polarity, propagates `make_implicit` metadata, installs branch weights, and optionally conjoins `experimental_widenable_condition` back into the branch.
