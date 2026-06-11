# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-exegesis/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-exegesis/BUILD.gn`
Defines generic `LLVMExegesisTests` with symbolization, MC/parser/object/support, `TargetParser`, and exegesis core lib. Role is architecture-agnostic exegesis utility testing. Risk/study: private include path to `tools/llvm-exegesis/lib` is part of the contract.
