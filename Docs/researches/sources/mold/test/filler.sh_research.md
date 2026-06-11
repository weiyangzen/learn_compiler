# Research: sources/mold/test/filler.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/filler.sh`
Purpose: tests `--filler` byte controls padding bytes in static output. Important symbols/config: aligned globals force padding; binary built with `0xfe` is patched to `0x00` and must match a binary linked directly with `0x00`. Dependencies/integration: compares raw `od` dumps. Risks/study notes: clever binary-diff strategy isolates filler-byte effects.
