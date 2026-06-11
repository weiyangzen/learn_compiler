# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/stats.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/stats.ts`
- Purpose: advanced dump of all trace metadata and all `stats` rows, with optional zero-value hiding.
- Important symbols: `loadStatsData`, `StatsTab`, `TraceMetadata`, `StatsSection`; `hideZeroValues` local UI state.
- Dependencies: `statsSpec` from `utils.ts`, metadata query with simple priority ordering, buttons/tooltips/icons.
- Integration role: catch-all diagnostics tab always present as “Info and Stats (advanced)”.
- Risks: tables are plain HTML, not virtualized; very large metadata/stats sets could be expensive to render. Multi-trace/machine visibility is inferred by unioning IDs from metadata and stats, which is correct but only after full load.
