# Research: sources/llvm-project/llvm/unittests/Transforms/Coroutines/CMakeLists.txt

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Coroutines/CMakeLists.txt`
Purpose: defines the coroutine unit test binary.

Important configuration: `LLVM_LINK_COMPONENTS` includes `Analysis`, `AsmParser`, `Core`, `Coroutines`, `Passes`, `Support`, `TargetParser`, and `TransformUtils`; `add_llvm_unittest(CoroTests ExtraRematTest.cpp)` creates the target; `LLVMTestingSupport` is linked privately.

Dependencies/integration: the selected link components match the tested pipeline setup and coroutine split implementation in `ExtraRematTest.cpp`. This is the build boundary between the coroutine transform code and gtest harness.

Risks/study notes: if `ExtraRematTest.cpp` starts depending on additional pass/IR utilities, this component list must stay aligned or link failures will appear. The test target is narrowly scoped to one file.
