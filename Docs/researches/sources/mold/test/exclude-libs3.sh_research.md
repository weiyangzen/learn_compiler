# Research: sources/mold/test/exclude-libs3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/exclude-libs3.sh`
Purpose: verifies `-exclude-libs=ALL` still exports needed non-archive symbols to satisfy internal references. Important symbols/config: archive member defines `bar` calling `foo`; object `c.o` defines `foo`; dynsym must contain `foo`. Dependencies/integration: tests interaction between hidden archive members and visible root definitions. Risks/study notes: export suppression must respect actual ABI needs.
