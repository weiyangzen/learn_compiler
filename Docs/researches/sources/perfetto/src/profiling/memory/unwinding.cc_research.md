# Research: sources/perfetto/src/profiling/memory/unwinding.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unwinding.cc`
- Purpose: implements stack unwinding of heap allocation records plus the async worker that drains client sockets/shared memory and hands records back to the main producer thread.
- Important symbols/config: `CreateRegsFromRawData`, `DoUnwind`, `UnwindingWorker`, `AllocRecordArena`, batching constants (`kUnwindBatchSize`, `kRecordBatchSize`), `kSkipMaps`.
- Dependencies/integration: heavy dependency on `unwindstack`, `/proc` maps/mem access, `SharedRingBuffer`, `WireMessage`, `base::UnixSocket`, task runners, and `UnwindingMetadata`; this is the central translation point from raw client wire records to `AllocRecord`/`FreeRecord`/`HeapNameRecord`.
- Risks/study notes: reparsing maps is rate-limited and may be retried once on invalid-map/dex-map warnings; destructor synchronizes via posted task and condition variable; disconnect handling is subtle because it can drain residual shared-memory bytes after socket closure.
