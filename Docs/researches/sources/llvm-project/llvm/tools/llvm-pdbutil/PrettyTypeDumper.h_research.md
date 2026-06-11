# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.h`
Declares the master type dumper used for pretty `---TYPES---` output. It exposes `start(const PDBSymbolExe&)`, category-specific `dump()` overrides, and `dumpClassLayout(const ClassLayout&)` for either declaration-only or full class-definition rendering. Integration hinges on `LinePrinter` plus downstream helpers like `EnumDumper`, `FunctionDumper`, and `ClassDefinitionDumper`.
