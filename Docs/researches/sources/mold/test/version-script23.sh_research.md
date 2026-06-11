# Research: sources/mold/test/version-script23.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script23.sh`
Purpose: tests escaping `?` in version-script patterns. Important symbols/config: assembler exports symbol literally named `foo?`, script pattern `foo\?` under `VER1`; dynsym should show `foo?@@VER1`. Dependencies/integration: escape handling in matcher/parser. Risks/study notes: rare but good parser regression.
