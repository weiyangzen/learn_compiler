# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ExecutionEngine/BUILD.gn`
Builds `ExecutionEngineTests` against core ExecutionEngine, Interpreter, Orc, RuntimeDyld, IR/MC, and Support. Role is generic execution-engine testing rather than backend-specific JITLink/MCJIT coverage. Risk/study: mixed engine deps may blur component boundaries in failures.
