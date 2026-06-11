# Research: sources/llvm-project/llvm/tools/lli/CMakeLists.txt

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/lli/CMakeLists.txt`
Build script for the `lli` executable. It declares a large link surface spanning legacy JIT (`MCJIT`, `RuntimeDyld`), ORC JIT (`OrcJIT`, `OrcShared`, `OrcTargetProcess`, `JITLink`), interpreter support, and optional profiling/debug event components gated by `LLVM_USE_OPROFILE`, `LLVM_USE_INTEL_JITEVENTS`, and `LLVM_USE_PERF`. Integration-wise it also conditionally builds `ChildTarget` when `LLVM_INCLUDE_UTILS` is enabled; study note: the link component list exposes that `lli` deliberately supports multiple execution backends in one binary.
