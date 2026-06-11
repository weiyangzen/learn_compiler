# Research: sources/llvm-project/llvm/tools/llvm-as-fuzzer/CMakeLists.txt

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-as-fuzzer/CMakeLists.txt`
Purpose: defines the libFuzzer target for the LLVM assembler. Important configuration: links `AsmParser`, `BitWriter`, `Core`, and `Support`, and builds via `add_llvm_fuzzer`. Integration role: minimal build glue for in-process fuzzing of parser and verifier behavior. Study note: no extra harness config here, so behavior is entirely in `llvm-as-fuzzer.cpp`.
