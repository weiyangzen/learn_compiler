# Research: sources/mold/test/debug-macro-section.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/debug-macro-section.sh`
Purpose: verifies `.debug_macro` emission/import handling for `-g3`. Important symbols/config: header `a.h` defines macros `A`/`B`; two objects include it; final check rejects `DW_MACRO_import` entries with offset `0x0`. Dependencies/integration: depends on `$OBJDUMP --dwarf=macro`; validates linker-side macro debug merging. Risks/study notes: failure mode is a malformed import reference rather than runtime breakage.
