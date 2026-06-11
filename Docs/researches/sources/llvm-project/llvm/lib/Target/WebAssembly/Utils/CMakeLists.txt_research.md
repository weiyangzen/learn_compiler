# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/CMakeLists.txt

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyUtils` helper library.
- Important configuration: currently contains `WebAssemblyTypeUtilities.cpp` and links `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `Support`, and `WebAssemblyDesc`.
- Integration/risk/study notes: shows the intended split between pure MC utilities and CodeGen-aware utility code.
