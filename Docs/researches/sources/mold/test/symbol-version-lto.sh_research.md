# Research: sources/mold/test/symbol-version-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version-lto.sh`
Purpose: verifies symbol versioning survives LTO in a shared library. Important symbols/config: LTO object aliases `foo_1` to `foo@@VER1`, version script exports `foo`; final symbol table must show `foo@@VER1`. Dependencies/integration: versioning plus LTO backend. Risks/study notes: small but important cross-feature regression.
