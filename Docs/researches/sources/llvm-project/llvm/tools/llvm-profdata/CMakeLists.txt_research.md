# Research: sources/llvm-project/llvm/tools/llvm-profdata/CMakeLists.txt

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-profdata/CMakeLists.txt`
Build script for the separate `llvm-profdata` tool, not `llvm-pdbutil`. It links LLVM components `Core`, `Object`, `ProfileData`, `Support`, builds from `llvm-profdata.cpp`, depends on generated intrinsics, and adds private links to `LLVMDebuginfod` and `LLVMHTTP`. Study note: this is ABI/build relevant only; no behavioral source is shown here.
