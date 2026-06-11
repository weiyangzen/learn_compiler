# Research: sources/mold/test/rodata-name.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/rodata-name.sh`
Purpose: tests output section naming/classification for various mergeable read-only input section names. Important symbols/config: inputs include `.rodata.str1.1`, `.rodata.foo`, `.rodata.x`, `.rodata.cst8`, and `.rodatabaz`; final executable should place contents into `.rodata.str1.1`, `.rodata.str4.4`, `.rodata.cst8`, and keep `.rodatabaz`. Dependencies/integration: merge-section naming heuristics. Risks/study notes: architecture skips highlight assembler grammar/alignment sensitivities.
