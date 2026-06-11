# Research: sources/llvm-project/llvm/utils/UnicodeData/CMakeLists.txt

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/UnicodeData/CMakeLists.txt`
Build configuration for the Unicode-name generator utility. It links LLVM `Support` and registers `UnicodeNameMappingGenerator.cpp` as an `add_llvm_utility`, so this file is the build-system hook that makes the generator available.
