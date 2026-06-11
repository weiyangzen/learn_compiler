# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/TypeQualifiersTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/TypeQualifiersTest.cpp`
PDB input for type qualifier rendering. It stresses `const`, `volatile`, `__restrict`, member pointers, restricted member functions, typedefs of qualified pointer/array types, and namespace-scoped data. Integration role is validating CodeView-to-text formatting of qualifiers; risk is that `__restrict` and member-function qualifiers are compiler-extension-heavy and may change emission details.
