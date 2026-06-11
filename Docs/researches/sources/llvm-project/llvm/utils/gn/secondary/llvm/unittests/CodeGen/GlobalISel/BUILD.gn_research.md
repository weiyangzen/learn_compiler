# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/GlobalISel/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CodeGen/GlobalISel/BUILD.gn`
Builds `GlobalISelTests` with `CodeGen/GlobalISel`, MIR parser, FileCheck, MC, and target libs, using a custom main. The source list spans legalization, instruction selection, CSE, pattern matching, and known-bits analysis. Risk/study: this is a concentrated entrypoint for GlobalISel internals and target bootstrapping.
