# Research: sources/mold/test/no-object-file.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-object-file.sh`
Purpose: verifies mold does not crash when final output contains no extracted object members. Important symbols/config: archive with only unused `foo`; direct `./mold -o exe a.a` should succeed. Dependencies/integration: extreme edge case for empty outputs. Risks/study notes: resulting executable is intentionally meaningless.
