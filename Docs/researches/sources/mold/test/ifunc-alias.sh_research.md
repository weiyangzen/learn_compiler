# Research: sources/mold/test/ifunc-alias.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-alias.sh`
Purpose: verifies an IFUNC symbol used as data (`bar2 = bar`) resolves to the same runtime address as direct function reference. Important symbols/config: `bar` is IFUNC resolving to `foo`; PIE and non-PIE executables both print equal pointers. Dependencies/integration: covers IFUNC alias materialization into data relocations. Risks/study notes: data-vs-call resolution consistency is the focus.
