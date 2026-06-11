# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16FrameLowering.h`
- Purpose: declares the `Mips16FrameLowering` specialization.
- Important symbols/configuration: overrides for prologue/epilogue emission, callee-save spill/restore hooks, reserved call frame decision, and callee-save determination.
- Dependencies: inherits from `MipsFrameLowering`.
- Integration role: backend interface boundary used by subtarget construction and codegen passes needing frame-lowering behavior.
- Risks: header is thin, so most behavioral understanding requires the `.cpp`; interface overrides imply Mips16 intentionally diverges from generic MIPS frame logic.
- Study notes: use as the method map when navigating frame-related call sites.
