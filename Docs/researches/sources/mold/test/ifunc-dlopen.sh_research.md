# Research: sources/mold/test/ifunc-dlopen.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-dlopen.sh`
Purpose: checks `dlsym` of an IFUNC in the main process matches direct call behavior. Important symbols/config: executable does `dlopen(NULL)` and `dlsym("foo")`, DSO defines IFUNC `foo`; runtime must print `foo foo` and equal-ish addresses. Dependencies/integration: IFUNC with dynamic loader symbol lookup. Risks/study notes: validates loader+linker contract, not just static relocations.
