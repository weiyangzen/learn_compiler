# Research: sources/mold/test/reloc-rodata.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/reloc-rodata.sh`
Purpose: currently disabled (`exit` immediately), but source indicates it was meant to test PIE rejection of relocations against read-only data from non-PIC code. Important symbols/config: `int * const bar = &foo` in non-PIC object; expected error mentions recompiling with `-fPIC`. Dependencies/integration: dormant test, not executed as provided. Risks/study notes: study value is limited unless re-enabled.
