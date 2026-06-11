# Research: sources/mold/test/weak-export-exe.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-export-exe.sh`
Purpose: checks executables do not export weak undefined symbols in dynsym by default. Important symbols/config: weak `foo()` in `main`; dynsym should omit it and runtime prints fallback `3`. Dependencies/integration: contrast with DSO weak-export behavior. Risks/study notes: important for executable ABI cleanliness.
