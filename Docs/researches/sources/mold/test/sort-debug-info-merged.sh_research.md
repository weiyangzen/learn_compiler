# Research: sources/mold/test/sort-debug-info-merged.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sort-debug-info-merged.sh`
Purpose: checks debug-info sorting still works when one input is itself a relocatable merge of mixed DWARF sizes. Important symbols/config: `c.o` is a merged object from DWARF64 and DWARF32 inputs; final maps must place `/c.o:(.debug_info)` before `/d.o:(.debug_info)` regardless of link order. Dependencies/integration: merged debug-unit sorting. Risks/study notes: TSAN skip as elsewhere.
