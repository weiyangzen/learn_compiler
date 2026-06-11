# Research: sources/mold/test/interpose.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/interpose.sh`
Purpose: verifies `-z interpose` sets the `INTERPOSE` dynamic flag on a DSO. Important symbols/config: shared `b.so` from simple `foo`. Dependencies/integration: DT_FLAGS/DT_FLAGS_1-style metadata coverage. Risks/study notes: runtime interposition semantics are not tested here.
