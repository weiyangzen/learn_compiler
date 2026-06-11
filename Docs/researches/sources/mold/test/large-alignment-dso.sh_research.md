# Research: sources/mold/test/large-alignment-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/large-alignment-dso.sh`
Purpose: checks DSOs can handle extremely aligned function sections. Important symbols/config: `hello` and `world` functions aligned to `32768` in custom sections, `greet()` calls both; consumer executable must run. Dependencies/integration: large section alignment across shared-library layout. Risks/study notes: skips i686, likely due to address-space/layout constraints.
