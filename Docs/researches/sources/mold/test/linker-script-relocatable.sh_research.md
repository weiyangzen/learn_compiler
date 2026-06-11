# Research: sources/mold/test/linker-script-relocatable.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script-relocatable.sh`
Purpose: checks linker scripts work as inputs to relocatable links. Important symbols/config: script `INPUT(a.o b.o)` fed to `./mold --relocatable`; resulting object links and runs. Dependencies/integration: combines script expansion with `-r`. Risks/study notes: TSAN build skipped due to unrelated cleanliness issue.
