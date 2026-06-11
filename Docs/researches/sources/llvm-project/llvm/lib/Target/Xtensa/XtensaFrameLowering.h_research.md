# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.h`
- Declares Xtensa frame lowering hooks over LLVM `TargetFrameLowering`.
- Key API: prologue/epilogue emission, call-frame pseudo elimination, spill/restore overrides, callee-save selection, pre-finalization processing, and `hasFPImpl`.
- Dependencies: stores subtarget, instr info, and register info references/pointers.
- Integration role: the per-target stack/ABI policy object used throughout prolog/epilog insertion and PEI.
- Study note: visible interface makes clear this target needs custom scavenging and callee-save logic, not just stack adjustments.
