# Research: sources/mold/test/versioned-undef.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/versioned-undef.sh`
Purpose: runtime test for calls to multiple versioned undefined symbols, including default-version fallback. Important symbols/config: DSO exports `foo@VER1`, `foo@VER2`, `foo@@VER3`, `bar@@VER3`; executable references each version explicitly and expects `1 2 3 3 4`. Dependencies/integration: versioned symbol binding in executable consumers. Risks/study notes: musl skipped because GNU symbol versioning support is incomplete.
