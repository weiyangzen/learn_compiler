# Research: sources/llvm-project/llvm/tools/llvm-itanium-demangle-fuzzer/DummyDemanglerFuzzer.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-itanium-demangle-fuzzer/DummyDemanglerFuzzer.cpp`
Purpose: dummy standalone entry point for the demangler fuzzer. It calls `runFuzzerOnInputs` with only `LLVMFuzzerTestOneInput`. Integration role: permits testing without libFuzzer linkage.
