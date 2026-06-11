# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/color_chip.scss

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/color_chip.scss`
Provides base layout for small inline category chips: font sizing, padding, rounded border, nowrap behavior. Colors are intentionally not hardcoded here; TS injects a CSS variable and global Memscope styles compute the mixed background. Integration role is to support `ColorChip` and filter/table badges. Risk/study note: styling depends on `styles.scss` defining `--_mixed`/border/background for `.pf-memscope-color-chip`.
