# Research: sources/llvm-project/llvm/test/ExecutionEngine/Interpreter/lit.local.cfg

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/Interpreter/lit.local.cfg`
Purpose: skip Interpreter tests when foreign-function-interface support is absent. Dependency is `config.enable_ffi`; integration role is preventing interpreter tests that require external calls from running in unsuitable builds.
