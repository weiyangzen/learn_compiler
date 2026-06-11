# Research: sources/llvm-project/llvm/tools/llvm-opt-fuzzer/DummyOptFuzzer.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/DummyOptFuzzer.cpp`
- Minimal non-libFuzzer entry point for standalone runs and build/test sanity checks.
- Delegates entirely to `llvm::runFuzzerOnInputs`, passing the standard `LLVMFuzzerTestOneInput` and `LLVMFuzzerInitialize` hooks declared `extern "C"`.
- Dependency is just `llvm/FuzzMutate/FuzzerCLI.h`.
- Integration role: keeps the real fuzz logic in `llvm-opt-fuzzer.cpp` while allowing ordinary execution without linking libFuzzer.
- Risk: none significant; this is glue code only.
