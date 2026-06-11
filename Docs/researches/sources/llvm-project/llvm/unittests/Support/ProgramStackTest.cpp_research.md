# Research: sources/llvm-project/llvm/unittests/Support/ProgramStackTest.cpp

Source group: `group-007260-32ae7a2e07aa`
Grouped report: `Docs/researches/groups/group-007260-32ae7a2e07aa_research.md`

## `sources/llvm-project/llvm/unittests/Support/ProgramStackTest.cpp`
- Purpose: tests `runOnNewStack()` and `getStackPointer()` by verifying execution occurs on a materially different stack.
- Important symbols/config: guarded by `LLVM_ENABLE_THREADS`; helper `func` returns a stack pointer from the spawned execution context; `Process::getPageSizeEstimate()` is used as a minimum distance threshold.
- Dependencies: `llvm/Support/ProgramStack.h`, `llvm/Support/Process.h`, gtest.
- Integration role: protects LLVM code that needs alternate stacks or stack-probing behavior from regressions in the stack-switching abstraction.
- Risks: relies on thread-backed implementation when threading is enabled and only checks distance heuristically, not exact stack topology.
- Study notes: the void-return and value-return overloads are both covered, which is useful when tracing template/`function_ref` dispatch.
