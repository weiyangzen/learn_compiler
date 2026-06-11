# Research: sources/mold/test/large-max-page-size.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/large-max-page-size.sh`
Purpose: basic runtime smoke test for `-zmax-page-size=0x200000` on a PIE. Important symbols/config: hello-world executable runs. Dependencies/integration: baseline for huge page alignment layout. Risks/study notes: no readelf assertion here; complements stricter `z-max-page-size.sh`.
