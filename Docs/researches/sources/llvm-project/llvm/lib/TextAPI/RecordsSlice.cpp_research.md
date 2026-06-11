# Research: sources/llvm-project/llvm/lib/TextAPI/RecordsSlice.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/RecordsSlice.cpp`
- Purpose: owns one target slice worth of parsed records and converts raw symbol names into structured globals/ObjC records.
- Important symbols/config: `addRecord`, `findContainer`, `findGlobal`/`findObjC*`, `addGlobal`, `addObjCInterface`, `addObjCCategory`, `addObjCIVar`, `copyString`, `getBinaryAttrs`, `visit`, plus `convertToInterfaceFile`.
- Dependencies/integration/risks/study notes: depends on `InterfaceFile`, `Record`, `Symbol`, and allocator-backed string lifetime management. This is the core normalization layer for ObjC symbol decomposition. Risks include ownership/lifetime assumptions around `copyString`, subtle linkage-merging rules for ObjC multi-symbol interfaces, and install-name-based grouping when building interface documents.
