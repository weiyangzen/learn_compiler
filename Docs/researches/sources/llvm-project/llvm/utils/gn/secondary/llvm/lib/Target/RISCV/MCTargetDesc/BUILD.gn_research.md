# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMRISCVDesc`. Key symbols: generated asm writer/instr/register/searchable-table/subtarget info and MC emitter; `group("tablegen")` exports multiple generated tables; sources include base info, ELF/MachO object writers, mat-int, object-file info, target streamer. Dependencies: MC, Support, compress-inst emitter target, TargetInfo, TargetParser. Integration: RISCV MC descriptor layer. Risks/study: searchable tables and compress emitter are both significant generated dependencies.
