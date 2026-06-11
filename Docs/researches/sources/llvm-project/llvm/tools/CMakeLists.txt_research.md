# Research: sources/llvm-project/llvm/tools/CMakeLists.txt

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/tools/CMakeLists.txt`
Purpose: top-level LLVM tools build orchestration, creating per-tool build options, gating some tools on global config (`LLVM_BUILD_LLVM_DYLIB`, `LLVM_USE_INTEL_JITEVENTS`, `LLVM_ENABLE_PIC`), ordering core tool subdirectories, and explicitly adding external projects like `clang`, `lld`, `mlir`, `flang`, `lldb`, `bolt`, and `polly`. Integration role is build-graph assembly; study risks are ordering-sensitive targets (`llvm-driver`, `ExternalProject` deps) and feature flags that silently disable tool directories.
