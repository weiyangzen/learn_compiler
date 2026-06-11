# Research: sources/mold/test/relocatable-compressed-debug-info.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-compressed-debug-info.sh`
Purpose: checks relocatable links preserve compressed debug info well enough for final executable to run. Important symbols/config: both inputs compiled `-g3 -gz`; merged object `c.o` links into a working exe. Dependencies/integration: compressed debug-section merge path under `-r`. Risks/study notes: weaker than the non-compressed debug test because it doesn’t inspect DWARF.
