# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/X86/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/X86/BUILD.gn`
Purpose: builds `LLVMExegesisX86`. Key symbols: `X86GenExegesis`, sources `Target.cpp` and `X86Counter.cpp`. Dependencies: TargetParser and internal X86 `MCTargetDesc`. Integration: X86-specific exegesis extension. Risks/study: counter handling suggests platform/perf-counter specificity lives here.
