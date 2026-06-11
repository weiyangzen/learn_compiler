# Research: sources/mold/test/tlsdesc-import.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc-import.sh`
Purpose: tests executable import of TLSDESC-mode TLS variables from a DSO. Important symbols/config: DSO defines `foo=5` and `bar`, executable writes `bar=7` then prints `5 7`. Dependencies/integration: imported TLSDESC access. Risks/study notes: compact dynamic TLS import example.
