# Research: sources/mold/test/export-dynamic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/export-dynamic.sh`
Purpose: verifies `--export-dynamic` exports visible globals from an executable but respects hidden visibility. Important symbols/config: assembler defines hidden `foo`, global `bar`, `_start`; dynsym should contain `bar` and `_start`. Dependencies/integration: direct mold link against a dummy shared object. Risks/study notes: hidden `foo` is implicit negative case.
