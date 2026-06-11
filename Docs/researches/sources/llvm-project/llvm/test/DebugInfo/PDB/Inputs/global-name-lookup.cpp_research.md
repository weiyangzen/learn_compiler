# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/global-name-lookup.cpp

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/global-name-lookup.cpp`
PDB fixture for global-name hash lookup, especially overloaded global functions and a static function. The important study note is in the comment: `OvlGlobalFn` must hash into the last bucket to exercise final-bucket lookup logic, so seemingly harmless renames can break the test’s intent.
