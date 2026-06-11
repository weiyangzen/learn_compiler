# Research: sources/mold/test/dependency-file.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dependency-file.sh`
Purpose: basic `-dependency-file` regression. Important symbols/config: one object, depfile must contain target `dependency-file/exe:` and prerequisite `a.o:`. Dependencies/integration: validates emitted Make-style dependency format. Risks/study notes: simpler than the LTO/response variants; mostly baseline coverage.
