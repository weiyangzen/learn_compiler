# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_tracing_session.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_tracing_session.ts`
- Purpose: ADB-specific bridge from a connected `AdbDevice` to Perfetto `TracingProtocol`/`ConsumerIpcTracingSession`.
- Important symbols/config: mutable module-global `tracedSocket`, `setTracedSocket()`, `createAdbTracingSession()`, `getAdbTracingServiceState()`, abstract-vs-filesystem socket address formatting.
- Dependencies/integration: central entrypoint used by all ADB targets and configured from plugin settings in `index.ts`.
- Risks/study notes: global `tracedSocket` creates implicit ordering/global-state coupling; error messages include the currently configured socket path.
