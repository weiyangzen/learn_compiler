# Research: sources/llvm-project/llvm/unittests/Target/WebAssembly/CMakeLists.txt

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/WebAssembly/CMakeLists.txt`
Purpose: registers WebAssembly target unit tests. Important configuration: backend include dirs, link components for MIR parsing and WebAssembly codegen/desc/info, and `add_llvm_target_unittest(WebAssemblyTests WebAssemblyExceptionInfoTest.cpp)`. Integration role: establishes a narrowly scoped WebAssembly test binary around exception analysis. Study note: dependency on `MIRParser` signals this suite consumes machine-level test inputs rather than IR-only tests.
