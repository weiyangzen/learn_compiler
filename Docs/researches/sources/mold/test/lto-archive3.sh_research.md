# Research: sources/mold/test/lto-archive3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-archive3.sh`
Purpose: checks duplicate symbol handling across multiple archives containing the same LTO object does not spuriously fail when only one copy is needed. Important symbols/config: two archives each hold same `foo` LTO object, main calls `foo`. Dependencies/integration: archive extraction and LTO resolution interplay. Risks/study notes: success implies proper one-definition extraction behavior.
