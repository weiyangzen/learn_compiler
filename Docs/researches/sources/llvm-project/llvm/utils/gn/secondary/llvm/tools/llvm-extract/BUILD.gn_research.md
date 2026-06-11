# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-extract/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-extract/BUILD.gn`
Purpose: builds `llvm-extract`. Key symbols: deps on bitcode IO, IR/IRReader, Passes, Support, IPO; source `llvm-extract.cpp`. Integration: module/function/global extraction tool. Risks/study: uses pass infrastructure, not just direct IR surgery.
