# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/tracing_session.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/tracing_session.ts`
- Purpose: contract for active tracing sessions returned by targets.
- Important symbols: `TracingSession`, `TracingSessionState`, `TracingSessionLogEntry`, `snapshot()`.
- Dependencies/integration: implemented by Chrome extension session and likely IPC sessions outside this subset.
- Risks/study notes: snapshot support is optional by behavior, not type; unsupported implementations return an error result.
