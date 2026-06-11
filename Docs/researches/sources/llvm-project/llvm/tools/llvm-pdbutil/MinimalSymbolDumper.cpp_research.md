# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.cpp`
- Implements a compact but detail-rich CodeView symbol dumper used by multiple `llvm-pdbutil` dump paths.
- Important symbols: many formatting helpers for flag enums/registers/machine types; `visitSymbolBegin/End`; `typeOrIdIndex`; and dozens of `visitKnownRecord` overloads for symbol record kinds such as `ProcSym`, `LocalSym`, `InlineSiteSym`, `FrameProcSym`, `PublicSym32`, and more.
- Dependencies: CodeView symbol/type record APIs, `LazyRandomTypeCollection`, `SymbolGroup` for string-table lookups, `LinePrinter`, and COFF formatting helpers.
- Integration role: shared visitor plugged into `CVSymbolVisitor` pipelines in PDB/global/object dump modes. It converts raw symbol records into stable textual summaries without owning traversal.
- Risks / study notes: output quality depends on seeing compile records that set `CompilationCPU`; otherwise it defaults to `X64`. Some inline annotation opcodes are documented here as only partially understood, which is useful context when interpreting unusual output.
