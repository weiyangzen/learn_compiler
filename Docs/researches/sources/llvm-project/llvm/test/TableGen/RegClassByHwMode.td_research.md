# Research: sources/llvm-project/llvm/test/TableGen/RegClassByHwMode.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegClassByHwMode.td`
Purpose: end-to-end test for `RegClassByHwMode` across instr info, asm matcher, disassembler, SDAG, and GlobalISel. Important symbols are modes `EvenMode`, `OddMode`, `Ptr64`; classes `XRegs_EvenIfRequired`, `YRegs_EvenIfRequired`, `MyPtrRC`; operands and instructions `MY_MOV`, `MY_STORE`, `MY_LOAD`; aliases and patterns; dependency is shared `Common/RegClassByHwModeCommon.td`. Integration role: verifies generation of lookup tables, match classes, decode helpers, mode-sensitive operand typing in matchers, and per-mode duplicated isel rules guarded by generated feature bits. Risk/study note: this is the central reference for dynamic register-class resolution by hw mode.
