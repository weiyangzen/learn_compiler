# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerConstantIntrinsics.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerConstantIntrinsics.cpp`
- Purpose: lowers remaining `llvm.is.constant` and `llvm.objectsize` intrinsics to concrete constants where possible, then performs local simplification and CFG cleanup driven by those constants.
- Important symbols: `lowerIsConstantIntrinsic()` maps manifest constants to `true`, everything else to `false`. `replaceConditionalBranchesOnConstant()` recursively simplifies users, then rewrites constant-fed conditional branches to unconditional branches and reports newly dead blocks. `lowerConstantIntrinsics()` walks the function in reverse postorder, collects target intrinsics, lowers them, and removes unreachable blocks if needed.
- Key dependencies: `lowerObjectSizeCall()` from memory builtins analysis, `replaceAndRecursivelySimplify()`, `DomTreeUpdater`, `InstructionSimplify`, `TargetLibraryInfo`, and CFG cleanup utilities like `removeUnreachableBlocks()`.
- Integration role: new PM function pass `LowerConstantIntrinsicsPass`; if transformed, it explicitly preserves `DominatorTreeAnalysis` because updates are applied incrementally.
- Risks: worklist entries can disappear or be replaced during recursive simplification, so it relies on weak value handles carefully. The pass only returns `!Worklist.empty()`, so “changed” is approximated by presence of candidate intrinsics rather than explicit replacement accounting.
- Study notes: useful as an example of combining intrinsic lowering with localized CFG simplification instead of a separate cleanup pass.
