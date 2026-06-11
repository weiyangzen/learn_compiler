# Research: sources/mold/test/lto-nostdlib.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-nostdlib.sh`
Purpose: checks `-flto -nostdlib` still produces a valid `_start` executable. Important symbols/config: LTO object defines `_start`, final symbol table must show it. Dependencies/integration: LTO without CRT/libc. Risks/study notes: useful for freestanding consumers.
