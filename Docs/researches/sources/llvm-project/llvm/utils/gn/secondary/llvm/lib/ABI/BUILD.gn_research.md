# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ABI/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ABI/BUILD.gn`
Purpose: defines `LLVMABI` as a static library. Key symbols: target `static_library("ABI")`, sources centered on ABI type/function/target mapping plus `Targets/BPF.cpp`. Dependencies: `Config:config`, `IR`, `Support`. Integration: sits above core IR/Support and below tools needing ABI metadata/utilities. Risks/study: only BPF target-specific source is listed here, so target ABI coverage should be checked against expectations elsewhere.
