# Research: sources/llvm-project/llvm/utils/LLVMVisualizers/CMakeLists.txt

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/LLVMVisualizers/CMakeLists.txt`
- Purpose: adds native debugger visualizer sources to the build/solution without creating an executable target.
- Important configuration: guarded by `LLVM_ADD_NATIVE_VISUALIZERS_TO_SOLUTION`; defines `LLVM_VISUALIZERS` as `llvm.natvis`, creates `add_custom_target(LLVMVisualizers SOURCES ...)`, and folders it under `"LLVM/Misc"`.
- Integration role: IDE/build-system convenience only, especially for Visual Studio natvis inclusion.
- Risks/study notes: deliberately bypasses `add_llvm_utilities()` because that macro would try to build an executable. No install/package logic is shown here.
