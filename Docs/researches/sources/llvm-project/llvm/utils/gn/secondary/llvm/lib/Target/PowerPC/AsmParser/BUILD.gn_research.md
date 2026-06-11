# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/PowerPC/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/PowerPC/AsmParser/BUILD.gn`
Purpose: builds `LLVMPowerPCAsmParser`. Key symbols: `PPCGenAsmMatcher` visible to parser and codegen. Dependencies: MC, MCParser, Support, PPC desc/info. Integration: PowerPC asm parsing. Risks/study: shared matcher dependency again indicates backend includes generated asm matcher data.
