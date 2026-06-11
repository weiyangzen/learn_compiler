# Research: sources/mold/test/nocopyreloc.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/nocopyreloc.sh`
Purpose: checks normal copy relocations work, and `-z nocopyreloc` rejects non-PIC data accesses needing them. Important symbols/config: shared vars `foo`/`bar`, non-PIC main prints values; second link with `-z,nocopyreloc` must fail asking to recompile with `-fPIC`. Dependencies/integration: copy relocation policy. Risks/study notes: many arch skips because copy-reloc behavior varies.
