# Research: sources/llvm-project/llvm/tools/vfabi-demangle-fuzzer/CMakeLists.txt

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/vfabi-demangle-fuzzer/CMakeLists.txt`
- Purpose: defines a libFuzzer target for the VFABI demangler.
- Configuration: links `Analysis`, `AsmParser`, `Core`, `Support`; builds `vfabi-demangler-fuzzer` from `vfabi-demangler-fuzzer.cpp` using `add_llvm_fuzzer`.
- Integration role: hooks the demangler into LLVM’s fuzzing infrastructure rather than normal tool binaries.
- Study note: component list is small because the harness only needs enough IR context to construct a module and function type.
