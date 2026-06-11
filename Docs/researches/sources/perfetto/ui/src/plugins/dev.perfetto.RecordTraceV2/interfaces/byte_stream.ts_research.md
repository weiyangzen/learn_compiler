# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/byte_stream.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/byte_stream.ts`
- Purpose: minimal abstract byte-stream contract with `onData`/`onClose` callbacks.
- Important symbols: abstract `connected`, `write()`, `close()`.
- Dependencies/integration: common foundation for ADB streams and tracing protocol transports.
- Risks/study notes: callback assignment is manual and untyped beyond `Uint8Array`; backpressure is not represented.
