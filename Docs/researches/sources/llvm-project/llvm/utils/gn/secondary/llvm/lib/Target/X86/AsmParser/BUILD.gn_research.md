# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/AsmParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/AsmParser/BUILD.gn`
Purpose: builds `LLVMX86AsmParser`. Key symbols: uses parent-generated `X86GenAsmMatcher` and `X86GenInstrMapping`; source `X86AsmParser.cpp`. Dependencies: MC, MCParser, Support, X86 desc/info. Integration: X86 asm parser consumes multiple generated tables from the parent backend. Risks/study: generation is centralized in parent `BUILD.gn`, not local.
