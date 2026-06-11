# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-function.cpp

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/every-function.cpp`
Function-signature fixture for PDB covering calling conventions (`__cdecl`, `__stdcall`, `__fastcall`, `__vectorcall`, `__thiscall`), member qualifiers, parameter passing forms, modified/pointer parameters, RVO, and virtual inheritance. The visible dependency is x86 codegen for correct calling-convention records.
