# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.h`
Small declaration-only wrapper around enum pretty-printing. `EnumDumper` inherits `PDBSymDumper`, stores a `LinePrinter&`, and exposes only `start(const PDBSymbolTypeEnum&)`. Integration is via `TypeDumper` and name-based pretty lookup in `llvm-pdbutil.cpp`.
