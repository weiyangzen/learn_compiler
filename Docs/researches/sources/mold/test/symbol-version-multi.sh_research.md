# Research: sources/mold/test/symbol-version-multi.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version-multi.sh`
Purpose: checks multiple `.symver` aliases for one implementation produce both non-default and default versions. Important symbols/config: `foo@TEST1` and `foo@@TEST2`, version script defines `TEST1/2/3`; dynsym should show both aliases. Dependencies/integration: multiple-version alias materialization. Risks/study notes: version script includes an unused node `TEST3`, showing it doesn’t interfere.
