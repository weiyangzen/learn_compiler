# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.cpp`
Core pretty-printer for function types and concrete functions. It formats calling conventions, class scopes, pointer/reference-to-function syntax, argument lists, qualifiers, virtual/pure-virtual markers, and function extent metadata (`[start+prologue - end-epilogue | sizeof=...]`) using `PDBSymbolFuncDebugStart/End`, `CPURegister`, and nested type dumping. Dependencies include many PDB type classes plus `BuiltinDumper`; risks are syntax edge cases around member function pointers/references, implicit calling-convention suppression rules, and multiple places where missing type/signature data degrade to partial output rather than explicit diagnostics.
