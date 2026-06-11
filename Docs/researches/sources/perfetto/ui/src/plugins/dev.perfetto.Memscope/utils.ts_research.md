# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/utils.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/utils.ts`
Purpose: utility functions for chart point conversion and KB-oriented formatting. Important symbols are `counterPoints`, `niceKbInterval`, `maxSeriesKb`, `formatKb`, and `billboardKb`; all use SI-style thresholds of 1000 KB/MB/GB. Dependencies are minimal, only `TsValue` from `live_session`. Integration role: used broadly across Memscope tabs/profile widgets for consistent units and chart tick sizing. Risk/study note: SI formatting is explicit; any caller expecting binary KiB/MiB semantics would get different labels.
