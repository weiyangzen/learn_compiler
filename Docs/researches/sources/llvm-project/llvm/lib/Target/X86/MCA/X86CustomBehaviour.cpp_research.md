# Research: sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.cpp`
- Purpose: implements X86-specific llvm-mca instruction post-processing not expressible in scheduling models alone.
- Important symbols: `X86InstrPostProcess::setMemBarriers`, `useStackEngine`, `postProcessInstruction`, factory `createX86InstrPostProcess`, and exported initializer `LLVMInitializeX86TargetMCA`.
- Behavior: marks `MFENCE` as both load/store barrier, `LFENCE` as load barrier, `SFENCE` as store barrier; for `PUSH`/`POP`, removes the `RSP` def to approximate stack-engine optimization.
- Integration role: registers an `InstrPostProcess` hook for both x86-32 and x86-64 targets through `TargetRegistry::RegisterInstrPostProcess`.
- Risks/study notes: comments explicitly admit the stack-engine model is incomplete, especially for sync-uops and `PUSHF/POPF`; analysis consumers should treat this as a deliberate approximation, not a precise microarchitectural model.
