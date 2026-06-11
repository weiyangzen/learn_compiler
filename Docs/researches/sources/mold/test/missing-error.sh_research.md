# Research: sources/mold/test/missing-error.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/missing-error.sh`
Purpose: basic undefined-symbol diagnostic test. Important symbols/config: `main` calls undefined `foo`; error log must contain `undefined symbol: foo` and an origin line `>>> ...a.o`. Dependencies/integration: user-facing error formatting. Risks/study notes: origin tracing is as important as the primary message.
