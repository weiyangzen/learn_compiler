# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DebugInfo/GSYM/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DebugInfo/GSYM/BUILD.gn`
Purpose: builds `LLVMDebugInfoGSYM` for GSYM symbol file creation/reading. Key symbols: creators/readers for v1/v2, transformers, headers, line/callsite/inline data, merged functions info. Dependencies: `MC`, `Support`, `TargetParser`. Integration: powers `llvm-gsymutil` and symbolization workflows. Risks/study: versioned reader/writer split suggests on-disk format evolution is central.
