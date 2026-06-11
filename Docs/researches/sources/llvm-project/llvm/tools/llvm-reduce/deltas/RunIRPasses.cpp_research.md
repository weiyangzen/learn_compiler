# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/RunIRPasses.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/RunIRPasses.cpp`
Lets llvm-reduce invoke an arbitrary textual IR pass pipeline as a reduction step. Config is `-ir-passes`, defaulting to a small optimization pipeline; `PassInstrumentationCallbacks` are used so optional passes only run when `!O.shouldKeep()`. Dependencies are the new pass manager and pipeline parser. Risk is that reduction behavior now depends on pass semantics and optional-pass instrumentation, making opportunity counting less intuitive than explicit reducers.
