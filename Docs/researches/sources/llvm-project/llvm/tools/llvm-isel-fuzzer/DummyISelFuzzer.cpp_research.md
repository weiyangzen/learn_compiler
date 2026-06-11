# Research: sources/llvm-project/llvm/tools/llvm-isel-fuzzer/DummyISelFuzzer.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-isel-fuzzer/DummyISelFuzzer.cpp`
Purpose: standalone `main` for non-libFuzzer execution. It delegates directly to `llvm::runFuzzerOnInputs` with `LLVMFuzzerTestOneInput` and `LLVMFuzzerInitialize`. Integration role: lets the target be built/testable without libFuzzer; risk surface is minimal.
