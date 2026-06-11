# Research: sources/mold/test/z-dynamic-undefined-weak-exe.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-dynamic-undefined-weak-exe.sh`
Purpose: checks `-z dynamic-undefined-weak` causes weak undefined symbols in executables to appear in dynsym. Important symbols/config: weak `fn()` in PIE executable; default dynsym omits it, flagged link includes it. Dependencies/integration: executable weak export policy toggle. Risks/study notes: complements DSO variants.
