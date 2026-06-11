# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEFrameLowering.h

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEFrameLowering.h`
Declares the SE frame-lowering subclass interface for prologue/epilogue emission, frame-index reference computation, callee-save spilling, reserved call-frame policy, and interrupt helper stubs. It is straightforward, but it marks where SE-specific frame behavior diverges from generic `MipsFrameLowering`.
