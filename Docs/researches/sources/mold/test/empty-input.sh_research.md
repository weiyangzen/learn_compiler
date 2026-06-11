# Research: sources/mold/test/empty-input.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/empty-input.sh`
Purpose: verifies zero-byte object input is rejected as unknown file type. Important symbols/config: `touch $t/a.o`; link must fail with `unknown file type`. Dependencies/integration: input validation baseline. Risks/study notes: important to fail cleanly rather than crash.
