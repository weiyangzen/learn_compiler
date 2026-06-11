# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/CMakeLists.txt

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyInfo` component.
- Important configuration: compiles only `WebAssemblyTargetInfo.cpp`, links `MC` and `Support`, and depends on `WebAssemblyCommonTableGen`.
- Integration/risk/study notes: this is the minimal target-registration layer beneath the heavier MC/codegen components.
