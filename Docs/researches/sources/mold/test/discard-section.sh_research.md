# Research: sources/mold/test/discard-section.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/discard-section.sh`
Purpose: checks manual section discarding and undoing. Important symbols/config: object defines `.foo` and `.bar`; `--discard-section=.foo` removes one, later command discards both then restores `.foo` with `--no-discard-section=.foo`. Dependencies/integration: uses `readelf -SW`; covers section-level filtering rules. Risks/study notes: option ordering matters.
