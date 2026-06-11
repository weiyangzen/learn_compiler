# Research: sources/mold/test/version-script7.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script7.sh`
Purpose: checks that a version script with `VER_X1 { *; };` versions only defined symbols, not undefined imports. Important symbols/config: DSO defines `bar()` and references `foo`; dynsym should show plain `foo` and `bar@@VER_X1`. Dependencies/integration: undefined symbols must not be spuriously versioned. Risks/study notes: good semantic guard.
