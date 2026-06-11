# Research: sources/mold/test/dynamic-list.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-list.sh`
Purpose: exercises three ways to export selected executable symbols: `-dynamic-list`, `--export-dynamic-symbol-list`, and repeated `--export-dynamic-symbol`. Important symbols/config: `foo`/`bar` initially absent from dynsym, then present under each option form. Dependencies/integration: tests parser equivalence for symbol export controls. Risks/study notes: baseline for executable export selection.
