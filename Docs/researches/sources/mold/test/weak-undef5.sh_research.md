# Research: sources/mold/test/weak-undef5.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-undef5.sh`
Purpose: checks `--as-needed` still retains a DSO if it can satisfy a weak undefined function used at runtime. Important symbols/config: weak `foo()` in executable, shared `libfoobar.so` defines `foo`; final executable must keep `NEEDED libfoobar` and print `2`. Dependencies/integration: as-needed handling of weak refs. Risks/study notes: subtle because weak refs are often treated as optional.
