# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.cpp`
Implements callee-saved sets, reserved regs, frame-index elimination, and frame-register choice. Important details are different save sets for FP vs non-FP and interrupt vs normal functions, plus explicit offset rewriting relative to `SP` or `R4`; the riskiest logic is `eliminateFrameIndex`, which hardcodes saved-PC/FP layout assumptions and expands `ADDframe` into real instructions.
