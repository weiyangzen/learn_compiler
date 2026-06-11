# Research: sources/llvm-project/llvm/lib/TextAPI/RecordVisitor.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/RecordVisitor.cpp`
- Purpose: base visitor defaults plus `SymbolConverter`, which lowers parsed records into final exported symbol entries.
- Important symbols/config: `shouldSkipRecord`, `visitGlobal`, `visitObjCInterface`, `visitObjCCategory`, `addIVars`; handles ObjC class/meta/EH symbol synthesis and flat-namespace undefined-symbol retention.
- Dependencies/integration/risks/study notes: depends on `parseSymbol`, record/linkage flags, and `SymbolSet`; integration is via `RecordsSlice::visit` during interface conversion. There is visible duplication in `visitGlobal` where `addGlobal` is called before and again in the non-ObjC path, worth verifying as intentional or accidental.
