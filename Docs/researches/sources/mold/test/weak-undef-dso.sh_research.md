# Research: sources/mold/test/weak-undef-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-undef-dso.sh`
Purpose: runtime test for weak undefined calls inside a DSO, with and without a provider from the executable. Important symbols/config: `bar()` calls weak `foo` or returns `-1`; first exe prints `bar=-1`, second with `foo()` defined prints `bar=5`. Dependencies/integration: dynamic weak binding. Risks/study notes: clear demonstration of weak runtime resolution.
