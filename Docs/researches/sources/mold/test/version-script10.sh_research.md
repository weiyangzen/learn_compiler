# Research: sources/mold/test/version-script10.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script10.sh`
Purpose: tests bracket wildcard matching in version scripts. Important symbols/config: pattern `foo[12]` under `VER1`; `foo1` and `foo2` get `@@VER1`, `foo3` does not. Dependencies/integration: pattern engine regression. Risks/study notes: complements richer glob tests later.
