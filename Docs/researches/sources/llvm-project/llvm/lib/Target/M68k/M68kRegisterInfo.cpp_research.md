# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.cpp`
Implements physical-register policy: callee-saved masks, tail-call-legal classes, mega-register discovery, reserved registers, frame-index elimination, base-pointer decisions, and frame-register selection. Key routines are `getMatchingMegaReg`, `getMaximalPhysRegClass`, `getSpillRegisterOrder`, `getReservedRegs`, `eliminateFrameIndex`, `hasBasePointer`, and `canRealignStack`; constructor hardwires `SP`, `A6` as FP, `A5` as GOT base, `A4` as extra base pointer. Dependencies include generated register info, `M68kFrameLowering`, `M68kMachineFunctionInfo`, and command-line option `m68k-use-base-pointer`; risks are comments/FIXMEs around return-address register setup, a hardcoded `AfterFPPop = false`, and reliance on spill ordering matching `SPILL` classes.
