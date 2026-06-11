# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/XRay/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/XRay/BUILD.gn`
Purpose: builds `LLVMXRay`. Key symbols: trace/profile/block/FDR record readers/writers and instrumentation map support. Dependencies: Object, Support, TargetParser. Integration: runtime trace-analysis/tooling library for XRay tools. Risks/study: on-disk/runtime record formats are likely the main compatibility concern.
