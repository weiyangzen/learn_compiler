# Research: sources/mold/test/nostdlib.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/nostdlib.sh`
Purpose: verifies a freestanding direct mold link omits dynamic-linking sections. Important symbols/config: `_start` object linked alone; output must lack `.dynsym` and `.dynstr`. Dependencies/integration: no-CRT/no-libc baseline. Risks/study notes: simplest static freestanding output shape check.
