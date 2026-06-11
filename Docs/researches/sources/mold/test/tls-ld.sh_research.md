# Research: sources/mold/test/tls-ld.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-ld.sh`
Purpose: baseline local-dynamic TLS matrix across optimization levels and relaxation toggles. Important symbols/config: `foo` external TLS, `bar` static TLS, main reads both via addresses and direct access; all four variants print `3 5 3 5`. Dependencies/integration: local-dynamic TLS correctness. Risks/study notes: foundational for TLS relaxation work.
