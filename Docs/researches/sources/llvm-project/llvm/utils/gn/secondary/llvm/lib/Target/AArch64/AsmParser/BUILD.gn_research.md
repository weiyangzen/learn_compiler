# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/AsmParser/BUILD.gn`
Purpose: builds target-specific AArch64 assembly parser support. Key symbols: `AArch64GenAsmMatcher` and `LLVMAArch64AsmParser` with include dir `..`. Dependencies: CodeGen, MC, MCParser, Support, AArch64 target desc/info/utils, TargetParser. Integration: used by `llvm-mc`, objdump-style tools, and codegen components that need assembler matcher tables. Risks/study: matcher generation is shared with codegen via visibility.
