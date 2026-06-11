# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/recording_manager.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/recording_manager.ts`
Purpose: central controller for pages, providers, selected target, current trace session, saved configs, imported custom configs, serialization, and tracing lifecycle. Important symbols: `RecordingManager`, `CurrentTracingSession`, `loadConfig()`, `serializeSession()`, `restorePluginStateFromLocalstorage()`, `startTracing()`, and custom-config helpers. Dependencies/integration: owns `ConfigManager`, protobuf `TraceConfig`, storage schema types, presets, the app shell, and tracing session implementations returned by targets. Risks/study notes: `restorePluginStateFromLocalstorage()` invokes async page `deserialize()` methods without awaiting them; `CurrentTracingSession` filename formatting uses `getMonth()` and `getDay()` rather than month/day-of-month; starting a new trace cancels an old session but does not await cancellation completion.
