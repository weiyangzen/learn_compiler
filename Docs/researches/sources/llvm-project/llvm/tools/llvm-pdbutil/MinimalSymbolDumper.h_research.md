# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.h`
- Declares the symbol visitor used for compact symbol dumps.
- Important design points: two constructors support with/without a `SymbolGroup`; `setSymbolGroup` allows reuse across modules; generated `visitKnownRecord` declarations come from `CodeViewSymbols.def`.
- Integration role: callback object inserted into CodeView visitor pipelines after `SymbolDeserializer`.
- Study note: it holds both ID and type collections because CodeView symbol records can reference either namespace.
