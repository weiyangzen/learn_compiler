# Research: sources/llvm-project/llvm/tools/llvm-cas-fuzzer/DummyCASFuzzer.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cas-fuzzer/DummyCASFuzzer.cpp`
Purpose: standalone `main` for running the CAS fuzz target on corpus inputs outside libFuzzer’s generated main. Important symbols: `llvm::runFuzzerOnInputs` and forward declaration of `LLVMFuzzerTestOneInput`. Dependencies: `llvm/FuzzMutate/FuzzerCLI.h`. Integration role: lets the same fuzz target execute in ordinary CLI mode. Study note: all interesting logic lives in `cas-fuzzer.cpp`.
