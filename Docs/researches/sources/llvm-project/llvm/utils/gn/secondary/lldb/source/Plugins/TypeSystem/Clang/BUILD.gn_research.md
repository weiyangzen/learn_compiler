# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/TypeSystem/Clang/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/TypeSystem/Clang/BUILD.gn`
Builds the Clang-based type system plugin, depending on Clang AST/Basic/Frontend/Sema plus LLDB expression/runtime/symbol plugins. It sits at the center of Clang-backed type semantics in LLDB, and the visible risk is an explicit dependency cycle relationship with ExpressionParser and SymbolFile plugins.
