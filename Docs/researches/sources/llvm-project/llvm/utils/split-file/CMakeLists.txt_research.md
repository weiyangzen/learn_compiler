# Research: sources/llvm-project/llvm/utils/split-file/CMakeLists.txt

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/split-file/CMakeLists.txt`
- Purpose: CMake definition for the `split-file` utility.
- Key symbols/config: `LLVM_LINK_COMPONENTS` contains only `Support`; `add_llvm_utility(split-file split-file.cpp)` builds the executable.
- Dependencies / risks / study notes: minimal build glue; the visible integration point is that `split-file.cpp` relies only on LLVM Support-layer components.
