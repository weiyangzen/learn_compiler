# Research: sources/mold/test/tls-pic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-pic.sh`
Purpose: basic PIC executable TLS test with global-dynamic model annotations. Important symbols/config: external TLS `foo = 3`, static TLS `bar = 5`; runtime prints `3 5 3 5`. Dependencies/integration: straightforward GD TLS baseline. Risks/study notes: simpler counterpart to the matrix tests.
