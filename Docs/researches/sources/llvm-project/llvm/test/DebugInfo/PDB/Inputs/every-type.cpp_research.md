# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.cpp

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.cpp`
Large “kitchen sink” type fixture for PDB: struct/class/enum/nested enum/bitfields/static members/overloads/inheritance/virtual inheritance/union/array/modifiers and references. The point is to trigger many CodeView LF_* records from ordinary C++ source; runtime logic is irrelevant.
