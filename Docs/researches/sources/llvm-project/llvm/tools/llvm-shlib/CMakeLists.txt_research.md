# Research: sources/llvm-project/llvm/tools/llvm-shlib/CMakeLists.txt

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-shlib/CMakeLists.txt`
- Complex build logic for `libLLVM` and optionally `LLVM-C` shared libraries. Handles platform-specific export/versioning mechanisms, whole-archive linking, symlink compatibility, symbol export files, and Darwin/MSVC special cases.
- Important configuration knobs include `LLVM_BUILD_LLVM_DYLIB`, `LLVM_LINK_LLVM_DYLIB`, `LLVM_DYLIB_EXPORTED_SYMBOL_FILE`, `LLVM_BUILD_LLVM_C_DYLIB`, and linker capability flags. Risk/study note: this file is the real implementation surface for shared-library packaging; platform branches materially change symbol visibility and link semantics.
