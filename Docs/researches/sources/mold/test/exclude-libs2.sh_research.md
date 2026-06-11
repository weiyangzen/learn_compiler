# Research: sources/mold/test/exclude-libs2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/exclude-libs2.sh`
Purpose: checks `-exclude-libs` does not incorrectly hide a non-archive definition that overrides an archive symbol. Important symbols/config: archive `b.a` has assembler `foo`, object `c.o` defines C `foo`; final dynsym must still contain `foo`. Dependencies/integration: symbol provenance matters. Risks/study notes: regression against over-broad hiding by name alone.
