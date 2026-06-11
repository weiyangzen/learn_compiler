# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFrameLowering.h

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFrameLowering.h`
Declaration of `LoongArchFrameLowering`, the target-specific `TargetFrameLowering` subclass. It exposes the prologue/epilogue/callee-save/frame-index API surface and the helper queries `hasBP`, `getFirstSPAdjustAmount`, and `enableShrinkWrapping`, while keeping `determineFrameLayout` and `adjustReg` private. This is the compact interface-level view of what the implementation in the `.cpp` customizes.
