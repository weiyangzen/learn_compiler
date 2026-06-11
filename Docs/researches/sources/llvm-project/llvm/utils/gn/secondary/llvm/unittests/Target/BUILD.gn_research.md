# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/BUILD.gn`
Builds `TargetMachineCTests` against `AllTargetsCodeGens` only. Single-source role is testing target-machine C API/options across all codegens. Risk/study: all-target linkage is heavyweight for a small test.
