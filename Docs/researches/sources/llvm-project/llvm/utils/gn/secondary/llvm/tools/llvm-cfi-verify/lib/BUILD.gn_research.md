# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cfi-verify/lib/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cfi-verify/lib/BUILD.gn`
Purpose: defines `LLVMCFIVerify`. Key symbols: sources include public headers in the source list (`FileAnalysis.h`, `GraphBuilder.h`) plus implementation files. Dependencies: DWARF, Symbolize, MC, MCDisassembler, MCParser, Object, Support, TargetParser. Integration: reusable analysis engine behind the tool. Risks/study: header files listed as sources are harmless in GN but signal the library’s public API surface.
