# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.h`
Declaration for the public-symbol pretty dumper. The main integration points are `start(const PDBSymbolExe&)` and `dump(const PDBSymbolPublicSymbol&)`, making it usable both for bulk traversal and targeted symbol-by-name output. No policy lives here beyond storing `LinePrinter&`.
