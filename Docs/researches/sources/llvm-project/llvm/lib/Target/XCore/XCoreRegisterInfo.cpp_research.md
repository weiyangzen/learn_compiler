# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.cpp`
Implements register allocation metadata plus frame-index elimination for XCore. The main logic rewrites pseudo frame ops `LDWFI`/`STWFI`/`LDAWFI` into concrete FP- or SP-relative instructions, choosing immediate forms when offsets fit and scavenging scratch registers plus `loadImmediate` when they do not; it also defines reserved regs, callee-saved regs, and the frame register (`R10` when FP exists, otherwise `SP`). Dependencies include `XCoreInstrInfo`, `XCoreFrameLowering`, `RegisterScavenging`, `MachineFrameInfo`, and generated register metadata. Risks/study notes: offsets must be word-aligned and are converted from bytes to words; the implementation always requires register scavenging and has separate large-offset slow paths that are central to spill correctness.
