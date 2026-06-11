# Research: sources/llvm-project/llvm/unittests/Transforms/Scalar/CMakeLists.txt

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Scalar/CMakeLists.txt`
Purpose: defines the scalar optimization unittest target.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `Passes`, `Support`, `ScalarOpts`, and `TransformUtils`; builds `ScalarTests` from `LICMTest.cpp` and `LoopPassManagerTest.cpp`; links `LLVMTestingSupport`. It also applies a GCC 6.x–8.x workaround by suppressing `-Wno-unused-function` for `LoopPassManagerTest.cpp`.

Dependencies/integration: this is build glue for scalar pass unit tests, with an explicit compiler-version conditional.

Risks/study notes: the conditional warning workaround is a portability maintenance point. Any new scalar unittest file added here inherits the same target-wide link component set unless further adjusted.
