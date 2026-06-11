# Research: sources/llvm-project/llvm/unittests/IR/ValueTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/IR/ValueTest.cpp`
- Purpose: tests miscellaneous `Value`, `GlobalVariable`, and printing/slot-tracking behavior, including some C API coverage.
- Important symbols/configuration: checks `setName` shrinking, `isUsedInBasicBlock`, maximum alignment/address-space preservation in `getOrInsertGlobal`, `ModuleSlotTracker` printing and slot numbering, `replaceUsesOutsideBlock` updating debug records, and `GlobalVariable` initializer state through both C++ and `llvm-c/Core.h`.
- Dependencies/integration/risk/study notes: integrates IR parser, debug metadata, slot tracking, and C bindings. `replaceUsesOutsideBlock` is especially important because it asserts that `DbgVariableRecord` users participate in replacement logic; debug-info regressions here are easy to miss without this test.
