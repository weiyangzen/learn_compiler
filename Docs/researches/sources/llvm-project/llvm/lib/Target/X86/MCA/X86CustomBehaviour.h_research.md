# Research: sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.h`
- Purpose: declares the X86 llvm-mca post-processing hook class.
- Important symbols: `X86InstrPostProcess` deriving from `InstrPostProcess`, private helpers `setMemBarriers` and `useStackEngine`, override `postProcessInstruction`.
- Integration role: the class is the target-specific customization point consumed by `X86CustomBehaviour.cpp` registration code.
- Risks/study notes: header comments document intent clearly: this is for behavior not well captured by scheduling models, which implies future microarchitectural quirks may accumulate here.
