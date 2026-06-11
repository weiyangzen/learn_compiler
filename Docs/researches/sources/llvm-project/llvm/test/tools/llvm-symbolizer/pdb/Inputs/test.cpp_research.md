# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/pdb/Inputs/test.cpp

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/pdb/Inputs/test.cpp`
Purpose: source fixture used to build a Windows EXE/PDB for PDB symbolizer tests. Important symbols are namespace/member function `NS::Foo::bar`, free functions `foo` and `private_symbol`, `main`, and the `extern "C"` functions with `__cdecl`, `__stdcall`, `__fastcall`, and `__vectorcall`. Dependencies are CodeView/PDB generation via clang/lld-link. Integration role is providing varied symbol naming and calling-convention coverage; risk is ABI-decoration differences if the generating toolchain changes.
