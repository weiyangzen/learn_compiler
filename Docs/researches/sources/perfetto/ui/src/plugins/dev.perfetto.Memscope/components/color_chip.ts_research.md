# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/color_chip.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/color_chip.ts`
Purpose: lightweight chip component plus shared `chipColor()` helper that computes the pastel mixed color string used elsewhere, especially charts. Important symbols are `ColorChipAttrs`, `chipColor(color)`, and `ColorChip`; the component only sets `--pf-memscope-chip-color` and renders children. Dependencies: Mithril and `color_chip.scss`. Integration role: keeps process/OOM chip colors and chart series colors visually aligned. Risk/study note: because styling is split between this file and global SCSS, reuse outside Memscope styles would render an under-styled chip.
