# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMLoongArchDesc`. Key symbols: generated asm writer/instr/register/subtarget info and emitter; sources include base info, ELF backend/streamer/writer, inst printer, mat-int, and target streamer. Dependencies: MC, Support, TargetInfo, TargetParser. Integration: LoongArch MC support. Risks/study: `LoongArchBaseInfo.cpp` living in MCTargetDesc rather than a Utils lib is a useful layering note.
