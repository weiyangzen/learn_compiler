# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.yaml

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-type.yaml`
Hand-authored CodeView type stream fixture enumerating many LF_* records directly, including procedures, member functions, field lists, enums, class/interface/structure records, inheritance, and modifiers. It complements `every-type.cpp` by testing parser/printer behavior at the serialized-record level; risk is byte/schema brittleness.
