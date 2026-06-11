# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/traces.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/traces.ts`
- Purpose: per-trace session breakdown using `_metadata_by_trace`.
- Important symbols: `loadTracesData`, `TracesTab`, `TraceListSection`, `traceRowSpec`.
- Dependencies: module `std.traceinfo.trace`, grid widgets, `NUM_NULL/STR_NULL`.
- Integration role: optional tab shown when overview detects more than one trace in the session.
- Risks: file header year is `2026`, unlike surrounding 2025 files, which may simply reflect a future edit but is worth noting for provenance consistency.
