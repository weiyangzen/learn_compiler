# Research: sources/llvm-project/llvm/tools/llvm-reduce/llvm-reduce.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/llvm-reduce.cpp`
CLI entry point for the tool. It defines options for input mode, test command, output mode, pass iteration count, debug-environment preservation, and output replacement; `main` parses args, detects IR vs MIR, parses the input into a `ReducerWorkItem`, builds a `TestRunner`, checks initial interestingness, then calls `runDeltaPasses` from `DeltaManager` and writes the final output. Dependencies include command-line support, bitcode/codegen flag registration, and environment setup; integration-wise this is the only top-level executable driver. Main risks are many `exit`/error-return paths and the fact that interestingness is always checked on a temporary reserialized copy, not the raw original text.
