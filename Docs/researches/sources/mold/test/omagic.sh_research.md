# Research: sources/mold/test/omagic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/omagic.sh`
Purpose: checks `--omagic` creates a single writable/executable load segment in static non-PIE output. Important symbols/config: static hello-world; `readelf -lW` must show one `LOAD` and `RWE`. Dependencies/integration: classic OMAGIC layout semantics. Risks/study notes: security-relaxed mode; deliberately collapses text/data separation.
