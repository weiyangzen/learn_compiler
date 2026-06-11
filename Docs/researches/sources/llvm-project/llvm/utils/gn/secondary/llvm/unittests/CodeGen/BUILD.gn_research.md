# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/BUILD.gn`
Defines `CodeGenTests` with broad codegen, MIR parser, selection DAG, FileCheck, target libs, and `has_custom_main = true`. Role is the main LLVM codegen unit-test binary. Risk/study: custom main means test harness behavior may differ from default gtest setup.
