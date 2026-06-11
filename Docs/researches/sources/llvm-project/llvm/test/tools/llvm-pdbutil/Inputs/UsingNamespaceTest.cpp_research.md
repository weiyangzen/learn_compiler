# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/UsingNamespaceTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/UsingNamespaceTest.cpp`
Small PDB input for `using namespace` handling. Important symbols are namespace `NS`, `foo`, and unqualified call from `main`, which lets tests check how imported namespace names are reflected or resolved. Risk is minimal; the test is intentionally narrow.
