# Research: sources/mold/test/relocatable-mergeable-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-mergeable-sections.sh`
Purpose: checks mergeable string sections remain merged correctly through relocatable linking. Important symbols/config: assembler emits two `.rodata.str1.1` entries `Hello` and `World`; merged object should show them at offsets `0` and `7`. Dependencies/integration: mergeable-section handling under `-r`. Risks/study notes: good ABI/tooling relevance for SHF_MERGE/SHF_STRINGS.
