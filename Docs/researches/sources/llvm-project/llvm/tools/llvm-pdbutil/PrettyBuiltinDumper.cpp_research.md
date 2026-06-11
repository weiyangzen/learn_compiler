# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyBuiltinDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyBuiltinDumper.cpp`
- Pretty-printer for builtin PDB type symbols.
- Important symbols: `BuiltinDumper::start` and `getTypeName`; it handles const/volatile qualifiers and maps `PDB_BuiltinType` plus byte length to C/C++-style names.
- Dependencies: `PDBSymbolTypeBuiltin`, `LinePrinter`, and color helpers.
- Integration role: low-level component used by richer pretty-print flows when a symbol’s type resolves to a builtin.
- Risks / study notes: some mappings are coarse or legacy-oriented, e.g. `Float` length other than 4 becomes `"double"`, and `BCD` maps to `"HRESULT"` in visible code.
