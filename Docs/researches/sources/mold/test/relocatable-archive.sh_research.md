# Research: sources/mold/test/relocatable-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-archive.sh`
Purpose: checks `-r` with archive inputs extracts only needed members. Important symbols/config: archive contains `foo`, `bar`, `baz`; relocatable output linked from `d.o` referencing `foo` should include `foo`/`bar` but not `baz`. Dependencies/integration: archive extraction semantics under relocatable linking. Risks/study notes: TSAN skip again reflects mold build cleanliness, not script logic.
