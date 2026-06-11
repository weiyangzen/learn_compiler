# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Mips/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Mips/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMMipsDesc`. Key symbols: generated asm writer/instr/register/subtarget info and emitter; `group("tablegen")` visible to `../TargetInfo`; sources include ABI info/flags, asm backend, ELF/COFF streamers/writers, option records, target streamer. Dependencies: CodeGen, MC, Support, TargetInfo, TargetParser. Integration: MC/ABI description layer for Mips. Risks/study: ABI helpers live here, not in backend proper.
