# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/traced_websocket_provider.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/traced_websocket_provider.ts`
Purpose: Linux-only `RecordingTargetProvider` for websocket access to traced. Important symbols: `TracedWebsocketTargetProvider`, default target `ws://127.0.0.1:8037/traced`, `targets` map, `pairNewTarget()`, and empty `runPreflightChecks()`. Dependencies/integration: consumed by `RecordingManager` as one transport option; delegates target creation to the connection-management dialog. Risks/study notes: provider-level preflight checks are intentionally empty, so all meaningful connectivity validation happens per target.
