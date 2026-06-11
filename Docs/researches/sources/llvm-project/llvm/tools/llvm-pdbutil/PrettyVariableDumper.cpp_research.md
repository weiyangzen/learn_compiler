# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyVariableDumper.cpp`
Prints data members, globals, constants, `vfptr`, and `vbptr`-style entries with location-aware formatting. `start(const PDBSymbolData&, uint32_t Offset)` switches on `PDB_LocType` to emit virtual address, `this`-relative offsets, bitfields, or literal constants, while recursive `dump`/`dumpRight` methods reconstruct pointer/function/array declarator syntax around a variable name. Dependencies are broad PDB type support and `opts::pretty::ExcludeCompilerGenerated`; risks include using `VarType->getRawSymbol().getLength()` without a null check, the “hack” for function-pointer calling conventions, and limited handling for unsupported location types.
