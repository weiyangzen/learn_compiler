# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.cpp`
- Pretty-printer for compilands and their children, with optional source-line and child-symbol expansion.
- Important symbols: `start(const PDBSymbolCompiland&, CompilandDumpFlags)`, dump overloads for `PDBSymbolData`, `PDBSymbolFunc`, `PDBSymbolLabel`, `PDBSymbolThunk`, `PDBSymbolUsingNamespace`, and fallbacks for unknowns; it uses `shouldDumpSymLevel` and printer exclusion filters.
- Dependencies: PDB session/source-file/line APIs, symbol hierarchy classes, `PrettyFunctionDumper`, path/format helpers, and global pretty options.
- Integration role: user-facing summary view of a compiland’s contained code/data and source mapping information.
- Risks / study notes: zero-length functions are skipped; thunk formatting depends on thunk ordinal semantics, with incremental trampolines shown as source-to-target edges. Some child kinds (`CompilandDetails`, `CompilandEnv`, typedefs) are intentionally no-ops in visible code.
