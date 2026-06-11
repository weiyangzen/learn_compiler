# Research: sources/mold/test/z-rodynamic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-rodynamic.sh`
Purpose: verifies `-z rodynamic` makes `.dynamic` read-only in section flags. Important symbols/config: default executable shows `.dynamic ... WA`, flagged build shows `.dynamic ... A`. Dependencies/integration: section-permission hardening. Risks/study notes: section flags, not program headers, are inspected.
