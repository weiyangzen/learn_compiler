# Research: sources/mold/test/init.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/init.sh`
Purpose: checks `-init` emits DT_INIT only when the named symbol exists in the output. Important symbols/config: object defines `foo`; first exe with `-init,foo` has `(INIT)`, second with nonexistent symbol does not. Dependencies/integration: init-tag creation logic. Risks/study notes: silent ignore on missing symbol is part of observed behavior.
