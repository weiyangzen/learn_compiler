# Research: sources/mold/test/linker-script-error.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script-error.sh`
Purpose: checks linker-script parser reports unclosed comments cleanly. Important symbols/config: broken script `VERSION { ver_x /*`; error must mention `unclosed comment`. Dependencies/integration: parser diagnostics regression. Risks/study notes: separate from version-script semantic errors.
