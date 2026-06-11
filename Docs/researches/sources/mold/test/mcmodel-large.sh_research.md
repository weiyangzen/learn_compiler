# Research: sources/mold/test/mcmodel-large.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/mcmodel-large.sh`
Purpose: checks `-mcmodel=large` static non-PIE executables link and run. Important symbols/config: hello-world object compiled `-static -mcmodel=large`. Dependencies/integration: large code model layout/relocation support. Risks/study notes: gated by compiler support.
