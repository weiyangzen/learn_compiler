# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target.ts`
- Purpose: contract for a traceable device/session endpoint.
- Important symbols: `RecordingTarget`, `emitsCompressedtrace?`, `getServiceState()`, `disconnect()`, `startTracing()`.
- Dependencies/integration: implemented by ADB, Chrome extension, and other transport targets.
- Risks/study notes: transport implementations must also supply preflight checks and a `TracingSession`.
