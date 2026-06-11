# Research: sources/llvm-project/llvm/tools/llvm-isel-fuzzer/llvm-isel-fuzzer.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-isel-fuzzer/llvm-isel-fuzzer.cpp`
Purpose: libFuzzer target for fuzzing LLVM instruction selection on mutated IR bitcode. Important symbols are `createISelMutator`, `LLVMFuzzerCustomMutator`, `LLVMFuzzerTestOneInput`, `LLVMFuzzerInitialize`, and `handleLLVMFatalError`; dependencies include `IRMutator`, mutation strategies, bitcode helpers, target-machine creation, and legacy pass manager codegen emission. Integration role: parse/mutate/verify modules, retarget them to the chosen `-mtriple`, and run codegen passes through instruction selection; risks are global state (`TM`, `Mutator`), dependence on valid `-mtriple`, and hard `abort()` on LLVM fatal errors to hand control back to the fuzzer.
