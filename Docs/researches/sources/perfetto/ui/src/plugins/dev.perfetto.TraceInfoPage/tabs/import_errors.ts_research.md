# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/import_errors.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/import_errors.ts`
- Purpose: import-error tab that combines summarized `stats` categories with raw `_trace_import_logs` rows when counts align.
- Important symbols: `loadImportErrorsData`, `ImportErrorsTab`; local `ErrorCategory.logs`; `renderLogsGrid` with virtualized `Grid`; `parseArgs` via `parseJsonWithBigints`.
- Dependencies: stats helpers from `utils.ts`, `_trace_import_logs`, `getTraceInfos`, Mithril grid widgets.
- Integration role: richer than trace/data-loss tabs because it can show actual log timestamps, byte offsets, and parsed arg payloads.
- Risks: logs are matched to categories purely by `name`; if stats and logs diverge, UI falls back to summary grid. Row-height calculation depends on arg-count heuristic and may under/overestimate for long values. Category DOM id logic is duplicated here instead of reusing `categoryToId`.
