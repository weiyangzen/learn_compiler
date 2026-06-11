# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/AsmParser/BUILD.gn`
Purpose: builds `LLVMLoongArchAsmParser`. Key symbols: `LoongArchGenAsmMatcher` visible to both parser and codegen. Dependencies: MC, MCParser, Support, LoongArch desc/info. Integration: target asm parser with codegen sharing generated matcher. Risks/study: visibility comment implies generated matcher is needed beyond parser, likely for backend includes.
