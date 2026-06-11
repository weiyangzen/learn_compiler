# Research: sources/mold/test/z-pack-relative-relocs.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-pack-relative-relocs.sh`
Purpose: checks standard RELR packed relative relocations. Important symbols/config: system-link control may skip if unsupported; mold-linked PIE must run and dynamic section contain `RELR`, `RELRSZ`, `RELRENT`. Dependencies/integration: modern relocation compression ABI. Risks/study notes: counterpart to Android-specific packed-reloc tests.
