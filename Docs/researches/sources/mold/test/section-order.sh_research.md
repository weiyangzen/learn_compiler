# Research: sources/mold/test/section-order.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/section-order.sh`
Purpose: exercises the rich `--section-order` language: absolute placements, keywords (`EHDR`, `PHDR`, `TEXT`, etc.), synthetic symbols, alignment modifiers, and backward-address errors. Important symbols/config: custom `.fn1/.fn2` sections, several explicit order expressions, and assertions on section addresses and generated symbols like `ehdr_start`, `phdr_start`, `text_start`. Dependencies/integration: one of the most feature-dense layout tests. Risks/study notes: essential study file for mold’s section-order DSL.
