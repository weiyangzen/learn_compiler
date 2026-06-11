# Research: sources/mold/test/tlsdesc-static.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc-static.sh`
Purpose: checks TLSDESC works in static executables. Important symbols/config: main writes/reads TLS `foo`, static link prints `42` under relaxed and non-relaxed modes. Dependencies/integration: static TLSDESC relocation path. Risks/study notes: rare but important configuration.
