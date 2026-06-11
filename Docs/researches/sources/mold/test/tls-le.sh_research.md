# Research: sources/mold/test/tls-le.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-le.sh`
Purpose: tests local-exec TLS in executables, with and without relaxation. Important symbols/config: external `foo`, static `bar`, main prints `3 5 3 5`. Dependencies/integration: LE TLS model runtime correctness. Risks/study notes: unlike `tls-le-error.sh`, executable context is allowed.
