# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/pressure_swap.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/pressure_swap.ts`
Purpose: render PSI, page fault, swap usage, swap I/O, and LMK event views. Important symbols are the four `build*TimeSeries` helpers, `renderLmkPanel()`, and `renderPressureSwapTab()`. Dependencies: `LineChartSvg`, `Panel`, `Grid`, shared formatting helpers, and `SnapshotData`; it relies on rate conversion from `live_session.ts`. Integration role: one dashboard tab focused on reclaim/pressure behavior. Risks/study notes: swap charts are hidden when initial `SwapTotal` is zero, and LMK process names are best-effort joins against process lifetimes, so unnamed `(unknown)` rows are expected.
