# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/AsmParser/BUILD.gn`
Purpose: builds `LLVMBPFAsmParser`. Key symbols: `BPFGenAsmMatcher`, `BPFAsmParser.cpp`. Dependencies: MC, MCParser, Support, BPF desc/info. Integration: BPF textual asm support. Risks/study: no CodeGen dependency in parser target, unlike many other targets.
