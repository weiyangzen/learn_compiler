# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/websocket_utils.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/websocket_utils.ts`
Purpose: small websocket/ADB helper utilities. Important symbols: `prefixWithHexLen()`, `websocketInstructions()`, and `disposeWebsocket()`. Dependencies/integration: websocket instructions are embedded into connection error messages for traced-over-websocket flows. Risks/study notes: `prefixWithHexLen()` uses JavaScript string length, which is character-count rather than UTF-8 byte-count.
