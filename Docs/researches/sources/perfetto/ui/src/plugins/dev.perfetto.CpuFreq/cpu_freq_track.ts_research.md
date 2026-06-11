# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/cpu_freq_track.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/cpu_freq_track.ts`
- Purpose: custom renderer for CPU frequency tracks with optional idle overlay, mipmap-backed querying, hover tooltips, and efficient step-area drawing.
- Important symbols: `Data` holds fetched arrays and prebuilt `StepAreaBuffers`; `MipmapTables` abstracts temporary freq/idle virtual tables; `Config` wires track IDs and max Y value; `CpuFreqTrack` uses `QuerySlot`, `SerialTaskQueue`, `BufferedBounds`, and `AsyncDisposableStack`.
- Dependencies/integration: heavy integration with Perfetto engine SQL helpers (`createView`, `createPerfettoTable`, `createVirtualTable`), counter mipmap virtual tables, `Trace.taskTracker`, canvas renderer APIs, and `SliceTrack`-adjacent track interfaces.
- Behavior: builds intervalized frequency and idle tables, joins them if idle exists, materializes mipmaps, fetches min/max/last buckets at power-of-two resolution, then renders a step-area chart with hover highlighting and checkerboarding for unloaded regions.
- Risks: `assertTrue(BIMath.popcount(resolution) === 1)` assumes callers always provide power-of-two resolution; large fetched windows still allocate several typed arrays per query; hover computations rely on cached data coverage and may stale until redraw.
- Study notes: this is the most performance-sensitive file in the subset; the main design is “query once into typed buffers, render many times.”
