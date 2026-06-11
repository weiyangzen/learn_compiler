# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.h`
Declares `CompilandDumper`, a `PDBSymDumper` front-end for pretty-printing compilands and selected child symbols. Key surface is `start(const PDBSymbolCompiland&, CompilandDumpFlags)` plus `Flags { Children, Symbols, Lines }` and overrides for compiland details/env, data, funcs, labels, thunks, typedefs, unknowns, and namespaces. Depends on LLVM PDB symbol classes and `LinePrinter`; implementation is not shown here, so output format, traversal order, and filtering behavior are only visible through call sites in `llvm-pdbutil.cpp`.
