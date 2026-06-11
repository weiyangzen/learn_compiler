# Research: sources/mold/test/ifunc-static.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-static.sh`
Purpose: checks IFUNC support in fully static executables. Important symbols/config: same `foo -> hello` pattern as static PIE, but `-static`. Dependencies/integration: end-to-end static loader/startup relocation regression. Risks/study notes: static IFUNC support is often platform-sensitive.
