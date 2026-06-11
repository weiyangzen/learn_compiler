# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/async_websocket.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/websocket/async_websocket.ts`
Purpose: async convenience wrapper over browser `WebSocket` with sequential `waitForData()`/`waitForString()` semantics. Important symbols: `AsyncWebsocket.connect()`, `waitForData()`, `release()`, `rxBuf`, and `resolveRxPromiseIfEnoughDataAvail()`. Dependencies/integration: used to establish traced websocket connections before wrapping them as byte streams. Risks/study notes: `connect()` checks `WebSocket.CLOSED` twice, which looks like a typo where `CLOSING` was intended; repeated fixed-size reads advance `rxBufRead` without compaction, so long sessions rely on eventual clears rather than incremental reclaim.
