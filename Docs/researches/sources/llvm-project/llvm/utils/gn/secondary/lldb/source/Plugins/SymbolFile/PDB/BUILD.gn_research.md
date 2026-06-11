# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/PDB/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/PDB/BUILD.gn`
Builds the top-level PDB symbol-file plugin and generates PDB properties. It depends on NativePDB plus Clang AST/Lex, Symbol, Utility, and LLVM PDB support; integration-wise this is the user-facing PDB debug-info plugin layered over native parsing helpers.
