# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/AArch64/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/AArch64/CMakeLists.txt`
- Adds AArch64-specific include paths, link components, source `TargetTest.cpp`, and library `LLVMExegesisAArch64` into the shared exegesis unit-test target.
- Depends on generic exegesis CMake functions defined in the parent directory.
- Integration role: target-fragment registration gated by the parent `LLVM_TARGETS_TO_BUILD` logic.
