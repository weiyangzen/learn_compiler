# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/DWARF/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/SymbolFile/DWARF/BUILD.gn`
Builds the DWARF symbol-file plugin and generates its properties. It depends on Clang AST/Basic, Expression/Host/Interpreter, the Clang expression parser, ObjC language plugin, Symbol/Target/Utility/ValueObject, and LLVM DWARF support; this is a core debug-info engine, and the visible risk is large dependency breadth plus cycle pressure with TypeSystem Clang.
