# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/MCTargetDesc/BUILD.gn`
Purpose: defines AArch64 MC descriptor/emission support. Key symbols: asm writers (two variants), instr/register/subtarget info, MC code emitter, `group("tablegen")` exposing generated `.inc`s, and `MCTargetDesc` sources for asm backend, object writers, inst printer, streamer, exprs, and target streamer. Dependencies: CodeGen, MC, Support, TargetInfo, Utils, TargetParser. Integration: shared by assembler, disassembler, and codegen backend. Risks/study: split between public tablegen outputs and private emitter/writer generation is explicit and important.
