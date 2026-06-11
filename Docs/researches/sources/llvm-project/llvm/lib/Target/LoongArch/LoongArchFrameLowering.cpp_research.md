# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFrameLowering.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFrameLowering.cpp`
Implements target frame lowering: frame-pointer/base-pointer policy, stack-size alignment, SP adjustment synthesis, callee-save handling, scavenger slot reservation, prologue/epilogue emission, call-frame pseudo elimination, and frame-index reference calculation. Important routines are `adjustReg` (12-bit immediate splitting or materialized large adjustments), `processFunctionBeforeFrameFinalized` (emergency spill-slot heuristics for large functions, stack offsets, and CFR spills), `emitPrologue`/`emitEpilogue`, `getFirstSPAdjustAmount`, and `getFrameIndexReference`; dependencies include subtarget features, `LoongArchMachineFunctionInfo`, register info, DWARF CFI, and instruction builders. Risks are ABI correctness and offset-range heuristics: several decisions are tuned around 12-bit/11-bit immediate limits, stack realignment, and split-SP adjustments, so regressions here would affect unwind info and memory operand legality.
