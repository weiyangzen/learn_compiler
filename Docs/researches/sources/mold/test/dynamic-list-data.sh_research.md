# Research: sources/mold/test/dynamic-list-data.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-list-data.sh`
Purpose: tests `-dynamic-list-data` exports data symbols but not functions from an executable. Important symbols/config: `foo` is data, `bar` is function; dynsym should include only `foo`. Dependencies/integration: export-policy regression for executables. Risks/study notes: contrasts with function-focused dynamic-list tests.
