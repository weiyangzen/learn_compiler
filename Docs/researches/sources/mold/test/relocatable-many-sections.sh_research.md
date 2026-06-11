# Research: sources/mold/test/relocatable-many-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-many-sections.sh`
Purpose: stress test relocatable linking with 80,000 sections. Important symbols/config: huge assembler object plus simple C `main`, merged via `./mold -r`, final executable prints hello. Dependencies/integration: scale coverage for `-r`. Risks/study notes: complements non-relocatable many-section tests.
