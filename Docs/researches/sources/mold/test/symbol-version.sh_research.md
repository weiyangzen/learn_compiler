# Research: sources/mold/test/symbol-version.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version.sh`
Purpose: baseline symbol-versioning regression for three versions of `foo`, with `bar()` referencing default `foo`. Important symbols/config: `foo@VER1`, `foo@VER2`, `foo@@VER3`; final symbol table must show all three. Dependencies/integration: core `.symver` + version-script handling. Risks/study notes: strong introductory example.
