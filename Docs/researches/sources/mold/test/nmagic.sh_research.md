# Research: sources/mold/test/nmagic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/nmagic.sh`
Purpose: verifies `-nmagic` changes layout enough to reduce `_end` compared with default. Important symbols/config: freestanding `_start` executable with and without `-nmagic`; compares `end` symbol numeric values. Dependencies/integration: layout/segment-packing semantics. Risks/study notes: indirect check rather than program-header inspection.
