# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameToArgsOffsetElim.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameToArgsOffsetElim.cpp`
Implements a late machine pass that replaces the pseudo-instruction `FRAME_TO_ARGS_OFFSET` with a materialized immediate equal to final `MachineFrameInfo::getStackSize()`.

`XCoreFTAOElim::runOnMachineFunction` scans all machine instructions, finds the pseudo, and uses `XCoreInstrInfo::loadImmediate` to load the computed stack size into the destination register before erasing the pseudo. It requires `NoVRegs`.

Integration role: this closes the gap left by earlier lowering (`LowerFRAME_TO_ARGS_OFFSET`) that could not know final frame size until frame layout finished. Risk/study note: the replacement is whole-stack-size based, so its correctness depends on the backend’s definition of frame-to-args distance matching final stack layout conventions.
