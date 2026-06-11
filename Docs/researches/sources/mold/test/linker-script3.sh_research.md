# Research: sources/mold/test/linker-script3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script3.sh`
Purpose: verifies plain `INPUT(a.o)` in a script can resolve through command-line `-L` paths. Important symbols/config: `a.o` lives under `$t/foo`, script is elsewhere, final executable links with `-L$t/foo`. Dependencies/integration: object lookup from script text. Risks/study notes: path resolution semantics matter.
