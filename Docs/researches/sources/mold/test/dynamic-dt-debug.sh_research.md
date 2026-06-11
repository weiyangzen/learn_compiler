# Research: sources/mold/test/dynamic-dt-debug.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-dt-debug.sh`
Purpose: checks executables get a DT_DEBUG entry while shared libraries do not. Important symbols/config: `readelf --dynamic` on exe must show `(DEBUG)`; on shared object must not. Dependencies/integration: ELF metadata baseline. Risks/study notes: DT_DEBUG is loader-related and only meaningful for executables.
