# Research: sources/mold/test/weak-export-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-export-dso.sh`
Purpose: checks DSOs preserve weak undefined symbols in dynsym, regardless of `-z defs`. Important symbols/config: weak undefined `foo()` in shared object `b.so` and `c.so`; dynsym should show `WEAK DEFAULT UND foo`. Dependencies/integration: weak import/export semantics for DSOs. Risks/study notes: `-z defs` does not force resolution of weak refs.
