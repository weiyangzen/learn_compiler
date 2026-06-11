# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/traced_websocket_target.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/traced_websocket_target.ts`
Purpose: implements a websocket-backed live recording target over Perfetto consumer IPC. Important symbols: `TracedWebsocketTarget`, lazy `mgmtConsumer`, `runPreflightChecks()`, `getServiceState()`, `startTracing()`, and `createConsumerIpcChannel()`. Dependencies/integration: builds `TracingProtocol` over `AsyncWebsocket`/`WebSocketStream`, queries protobuf service state, and spawns `ConsumerIpcTracingSession` instances for recordings. Risks/study notes: `runPreflightChecks()` contains an `if (svcStatus === undefined)` branch that cannot fire from the current return type; management and recording channels are deliberately separated because traced consumer connections are single-use.
