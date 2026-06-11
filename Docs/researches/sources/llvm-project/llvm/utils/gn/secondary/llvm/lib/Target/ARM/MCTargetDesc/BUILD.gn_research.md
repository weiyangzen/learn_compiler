# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/ARM/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/ARM/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMARMDesc`. Key symbols: asm writer, instr/register/subtarget info, MC code emitter, `group("tablegen")`, and MC/backend/object-writer sources including unwind and Mach-O/COFF support. Dependencies: CodeGen, MC, MCDisassembler, Support, ARM target info/utils, TargetParser. Integration: shared MC layer for assembler/disassembler/backend. Risks/study: ARM unwind/object-format support is split here, not in backend proper.
