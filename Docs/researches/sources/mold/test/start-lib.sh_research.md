# Research: sources/mold/test/start-lib.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/start-lib.sh`
Purpose: checks `-start-lib/-end-lib` treat enclosed objects like an archive for extraction purposes. Important symbols/config: `foo` inside start-lib is unreferenced and omitted; following ordinary `b.o` defining `bar` remains present. Dependencies/integration: command-line library grouping semantics. Risks/study notes: matches GNU ld convenience-lib behavior.
