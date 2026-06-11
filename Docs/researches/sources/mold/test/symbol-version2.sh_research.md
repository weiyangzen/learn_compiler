# Research: sources/mold/test/symbol-version2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version2.sh`
Purpose: tests version script interacts correctly with `.symver` aliases and original symbol names. Important symbols/config: `foo@TEST` and `bar@TEST` created from `foo`/`bar1`; version script explicitly globals only `foo`; final dynsym should contain `foo@TEST`, `bar@TEST`, and the original `bar1`, but no `foo@@TEST`. Dependencies/integration: nuanced export selection. Risks/study notes: shows aliases can escape script patterns differently from originals.
