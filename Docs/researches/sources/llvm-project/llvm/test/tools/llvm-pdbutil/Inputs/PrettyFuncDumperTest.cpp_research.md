# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/PrettyFuncDumperTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/PrettyFuncDumperTest.cpp`
PDB input for pretty-printing function signatures. It covers free functions, array parameters, function-pointer typedefs, variadic functions, templates, anonymous-namespace overloads, namespace-scoped variadics, and member functions with/without varargs. Integration is direct: feed `llvm-pdbutil` dumper code with signature edge cases; risk lies in name mangling and signature rendering being MSVC/CodeView-specific.
