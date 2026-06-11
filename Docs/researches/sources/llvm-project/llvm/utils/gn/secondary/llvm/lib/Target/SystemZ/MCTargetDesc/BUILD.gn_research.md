# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/SystemZ/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/SystemZ/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMSystemZDesc`. Key symbols: dual asm writers (`GNU` and `HLASM`), instr/register/subtarget info, code emitter; sources include ELF/GOFF writers, HLASM streamer/printer, common printer, asm backend/info, target streamer. Dependencies: CodeGen, MC, Support, TargetInfo. Integration: SystemZ MC layer spans GNU and IBM HLASM syntaxes plus GOFF. Risks/study: dual-assembler support is an important distinguishing feature.
