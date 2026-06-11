# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AMDGPU/AsmParser/BUILD.gn`
Purpose: builds `LLVMAMDGPUAsmParser`. Key symbols: `AMDGPUGenAsmMatcher` and single parser source. Dependencies: CodeGen, MC, MCParser, Support, AMDGPU desc/info/utils, TargetParser. Integration: target asm front end for the AMDGPU stack. Risks/study: target utilities are required here, unlike some simpler targets, reflecting substantial shared operand/ISA support.
