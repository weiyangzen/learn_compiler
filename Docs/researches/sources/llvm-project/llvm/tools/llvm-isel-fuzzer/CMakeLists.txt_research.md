# Research: sources/llvm-project/llvm/tools/llvm-isel-fuzzer/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-isel-fuzzer/CMakeLists.txt`
Purpose: build configuration for the instruction-selection fuzzer. It links a broad set of codegen, IR mutation, bitcode, and fuzzer support components, and wires `llvm-isel-fuzzer.cpp` with `DummyISelFuzzer.cpp` as `DUMMY_MAIN`. Integration role: enables both libFuzzer and standalone sanity-test builds; study note is that the link component list mirrors an `llc`-like backend pipeline plus fuzzing utilities.
