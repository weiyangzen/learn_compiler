# Research: sources/llvm-project/llvm/tools/llvm-opt-fuzzer/CMakeLists.txt

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/CMakeLists.txt`
- Build recipe for the optimization-pass fuzzer.
- Links a very broad LLVM surface: IR, passes, codegen, all targets, mutators, and fuzzer CLI support. This matches a fuzz target that both mutates bitcode and runs arbitrary pass pipelines with target-aware setup.
- `add_llvm_fuzzer` with `DUMMY_MAIN DummyOptFuzzer.cpp` supports both libFuzzer and a standalone harness.
- Study note: inclusion of `AllTargets*` and `TargetParser` means initialization and target-machine creation are part of the fuzzed execution path.
