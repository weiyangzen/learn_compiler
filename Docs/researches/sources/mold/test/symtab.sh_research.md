# Research: sources/mold/test/symtab.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symtab.sh`
Purpose: tests local/global symbol visibility and version-script localization in final symtab. Important symbols/config: assembler locals `local1/local2`, globals `foo/bar/this_is_global`, and `module_local` made local by version script; `readelf --symbols` must reflect each binding. Dependencies/integration: symtab binding and version-script localization. Risks/study notes: direct mold invocation avoids driver noise.
