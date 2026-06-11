# Research: sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.cpp`
Executes the user-supplied interestingness test and writes the current best reduction. `run()` builds argv as `[test, test-args..., candidate-file]` and uses `sys::ExecuteAndWait`; `writeOutput()` serializes the current `ReducerWorkItem` to the chosen output format. Dependencies are LLVM process/file APIs plus `ReducerWorkItem`; integration-wise this is the only layer that talks to the external test command. Main risks are `exit(1)` on execution or output failures, and the convention that test success means exit status `0`, which is inverted into `return !Result`.
