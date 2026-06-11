# Research: sources/mold/test/preinit-array.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/preinit-array.sh`
Purpose: checks PREINIT_ARRAY dynamic tags are emitted only when needed. Important symbols/config: freestanding `_start` executable should have no PREINIT_ARRAY entry; second executable with `.preinit_array` section must have one. Dependencies/integration: synthetic dynamic tag generation based on section presence. Risks/study notes: preinit applies only to executables.
