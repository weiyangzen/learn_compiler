# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.ts`
- Purpose: source node that materializes a one-row time range, either static or dynamically synced to the current timeline selection.
- Important symbols: `TimeRangeSourceNodeAttrs {start,end,isDynamic}`, runtime `start/end` as `Time`, polling constant `SELECTION_POLL_INTERVAL_MS`, `validate`, `getStructuredQuery` via `StructuredQueryBuilder.fromTimeRange`, `toggleDynamicMode`, `updateFromSelection`, `dispose`.
- Dependencies: Mithril, time primitives (`Time`, `TimeSpan`), `PerfettoSqlTypes`, `Button`/`Switch`/`Anchor`/`Callout`, `InlineField`, `NodeIssues`, and doc/detail widgets.
- Integration role: converts timeline context into query-builder input, exposing `id/ts/dur` columns and optionally following live selection changes through polling.
- Risks: dynamic mode uses `window.setInterval` polling instead of subscription, so lifecycle cleanup is critical; validation is stricter than query generation because `getStructuredQuery` allows unset start/end to mean dynamic/full-trace bounds; manual numeric entry uses `BigInt` parsing but silently ignores invalid updates.
- Study notes: cloning always snapshots to static mode, which is a deliberate persistence/duplication choice rather than a faithful runtime-mode copy.
