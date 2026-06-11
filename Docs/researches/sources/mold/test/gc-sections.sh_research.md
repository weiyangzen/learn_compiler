# Research: sources/mold/test/gc-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gc-sections.sh`
Purpose: basic `-gc-sections` regression for functions and data emitted into individual sections. Important symbols/config: live/dead vars and funcs, with `main` using only live ones; symbol table before/after GC is compared. Dependencies/integration: standard section-GC behavior test. Risks/study notes: `live_var2 = two()` adds an initialized-data dependency worth noting.
