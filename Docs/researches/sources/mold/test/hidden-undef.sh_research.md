# Research: sources/mold/test/hidden-undef.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hidden-undef.sh`
Purpose: verifies hidden undefined references are rejected when only a DSO definition exists. Important symbols/config: executable object declares hidden `foo`; linking against `a.so` alone must fail with `undefined symbol: foo`. Dependencies/integration: visibility-aware undefined resolution. Risks/study notes: counterpart to `hidden-archive.sh`.
