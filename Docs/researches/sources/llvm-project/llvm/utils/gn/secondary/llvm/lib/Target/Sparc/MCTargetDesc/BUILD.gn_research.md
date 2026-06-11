# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Sparc/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Sparc/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMSparcDesc`. Key symbols: generated asm writer/instr/register/searchable-table/subtarget info and emitter; sources cover backend, ELF writer, printer, expr, target streamer. Dependencies: MC, Support, TargetInfo, TargetParser. Integration: Sparc MC support. Risks/study: searchable tables are exported publicly here.
