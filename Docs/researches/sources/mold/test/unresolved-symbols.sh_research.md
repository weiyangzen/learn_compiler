# Research: sources/mold/test/unresolved-symbols.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/unresolved-symbols.sh`
Purpose: checks `-unresolved-symbols=` modes and warning/error combinations for executable unresolved refs. Important symbols/config: `main` calls undefined `foo`; default/report-all fail, `ignore-all` succeeds and omits dynsym `foo`, `report-all + --warn-unresolved-symbols` prints warning, `ignore-in-object-files` suppresses, `ignore-in-shared-libs` still errors. Dependencies/integration: unresolved-symbol policy matrix. Risks/study notes: naming of modes is subtle; this file is a strong reference.
