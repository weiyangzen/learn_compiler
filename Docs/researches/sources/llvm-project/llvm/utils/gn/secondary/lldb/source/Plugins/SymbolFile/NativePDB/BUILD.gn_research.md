# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/NativePDB/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/NativePDB/BUILD.gn`
Builds native PDB symbol-file support, depending on LLVM CodeView/PDB plus Clang AST/Lex and LLDB object/symbol layers. Its source list shows DWARF-expression translation, AST building, and PDB indexing; study should note it is the lower-level/native PDB implementation that the higher-level `PDB` plugin wraps.
