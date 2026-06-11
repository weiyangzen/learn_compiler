# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyExternalSymbolDumper.cpp`
Prints external/public symbols from a `PDBSymbolExe`. `start()` enumerates `PDBSymbolPublicSymbol` children, and `dump()` filters by `Printer.IsSymbolExcluded`, then emits `public [VA] name` with colored address formatting. Depends on public-symbol enumeration and `format_hex`; notable limitation is that only virtual address and linkage name are shown, with no section/flags/details.
