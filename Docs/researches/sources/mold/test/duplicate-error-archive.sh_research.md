# Research: sources/mold/test/duplicate-error-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/duplicate-error-archive.sh`
Purpose: makes sure duplicate symbols are tolerated for repeated archives normally but diagnosed under `--whole-archive`. Important symbols/config: archive `b.a` contains `foo`; linking same archive twice succeeds unless both are forced in via `--push-state,--whole-archive`. Dependencies/integration: tests archive extraction semantics vs full inclusion. Risks/study notes: diagnostic must mention duplicate `foo`.
