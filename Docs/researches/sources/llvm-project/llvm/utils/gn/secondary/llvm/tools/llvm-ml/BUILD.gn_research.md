# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-ml/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-ml/BUILD.gn`
Purpose: builds `llvm-ml` plus `llvm-ml64` symlink. Key symbols: TableGen `Opts`, symlink group, driver executable; sources `Disassembler.cpp`, `llvm-ml.cpp`. Dependencies: MC, MCParser, Option, Support, TargetsToBuild, TargetParser. Integration: MASM-compatible frontend. Risks/study: only `llvm-ml64` symlink is unconditional here.
