# Research: sources/mold/test/tls-nopic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-nopic.sh`
Purpose: checks GD-style TLS references from non-PIC code in a non-PIE executable. Important symbols/config: external TLS `foo`, static TLS `bar`; runtime prints `3 5 3 5`. Dependencies/integration: TLS access model without PIC. Risks/study notes: shows model annotations do not force PIC-only usage here.
