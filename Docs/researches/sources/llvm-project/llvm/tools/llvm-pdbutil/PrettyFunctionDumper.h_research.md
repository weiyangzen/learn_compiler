# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyFunctionDumper.h`
Defines the public API for function formatting. The important symbol is `enum class PointerType { None, Pointer, Reference }`, used to reuse the same printer for plain functions and function-pointer/reference types; overrides cover arrays, builtin, enum, function-arg shims, pointers, typedefs, and UDTs. Used by `TypeDumper`, `TypedefDumper`, `VariableDumper`, and direct pretty symbol dumping.
