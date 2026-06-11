# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ComplexPaddingTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ComplexPaddingTest.cpp`
PDB input source focused on complicated class padding and inheritance cases. Key symbols are `TestVB`, `TestNVB`, `TestVBLayout`, `TestIVBBase`, `TestIVBDerived`, and `TestIVBMergedDerived`, which combine virtual bases, non-virtual bases, destructors, and data members to force nontrivial layouts. It integrates into padding/layout tests; main risk is sensitivity to ABI layout rules and required declarations such as custom `operator delete` and virtual functions to force vftables/vbptr-like metadata.
