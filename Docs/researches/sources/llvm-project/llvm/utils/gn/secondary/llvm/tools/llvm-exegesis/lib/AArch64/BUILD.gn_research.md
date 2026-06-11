# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/AArch64/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/AArch64/BUILD.gn`
Purpose: builds `LLVMExegesisAArch64`. Key symbols: `AArch64GenExegesis` from `AArch64.td`; source `Target.cpp`; includes AArch64 target headers. Dependencies: CodeGen and internal AArch64 `MCTargetDesc`/`Utils`. Integration: target-specific exegesis support module. Risks/study: comments note it reaches into backend-internal tablegen internals, so layering is intentionally relaxed.
