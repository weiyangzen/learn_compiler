# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/cxx-cli-aux.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/cxx-cli-aux.cpp`
One-line C++/CLI auxiliary source compiled with `-clr`. Important symbol is `__declspec(appdomain) int PerAppDomain`, which should produce managed/CLI-specific metadata in the COFF object. Integration role is as an input object for `llvm-readobj` CLI/COFF inspection tests.
