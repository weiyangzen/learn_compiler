# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-mc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-mc/BUILD.gn`
Purpose: builds `llvm-mc`. Key symbols: deps on DWARFCFIChecker, MC, MCParser, Support, TargetsToBuild, TargetParser; sources `Disassembler.cpp` and main. Integration: assembler/disassembler swiss-army knife over MC layer. Risks/study: target breadth is via `TargetsToBuild`, not all-target disassemblers group.
