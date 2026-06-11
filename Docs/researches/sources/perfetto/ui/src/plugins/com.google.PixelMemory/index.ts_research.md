# Research: sources/perfetto/ui/src/plugins/com.google.PixelMemory/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PixelMemory/index.ts`
Purpose: adds command-driven process memory tracks and peak-memory annotations, optionally aggregating multiple PIDs. Key symbols: `setupTables()`, `registerMemoryCommand()`, `createAggregatedTrackAndGetTable()`, `prepareAnnotationData()`, `addMaxMemoryAnnotation()`, and `MAX_AGGREGATED_PIDS`. Dependencies/integration: depends on `addDebugCounterTrack`, `notes`, `sql_utils` helpers (`createView`, `createVirtualTable`, `createPerfettoTable`), `AsyncDisposableStack`, and modules `android.gpu.memory` / `linux.memory.process`. Risks/study notes: PID input is not numerically validated before SQL interpolation; many temporary SQL entities are created; single-PID max query relies on alias `value` in `WHERE`, which is SQL-dialect-sensitive.
