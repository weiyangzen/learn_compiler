# Research: sources/llvm-project/llvm/lib/Target/VE/AsmParser/CMakeLists.txt

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/AsmParser/CMakeLists.txt`
- Purpose: builds the VE assembly parser component.
- Important symbols/config: source `VEAsmParser.cpp`; links `CodeGenTypes`, `MC`, `MCParser`, `Support`, `VEDesc`, `VEInfo`; added to component `VE`.
- Dependencies/integration: parser depends on both target-description and target-info layers.
- Risks: if link components drift from parser code needs, registration/build failures appear at component level.
- Study notes: indicates the parser lives in the MC layer, not full codegen.
