# Research: sources/perfetto/src/trace_processor/importers/common/gpu_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/gpu_tracker.cc`
Implements GPU table interning plus flow correlation between CPU-side track-event slices, GPU render-stage slices, and wait/termination slices. Key symbols: `GetOrCreateGpu`, `SetGpuInfo`, and the four `Add*` methods; metadata lands in `GpuTable`, strings are interned in storage, and flows are emitted through `FlowTracker`. Integration role is importer-side stitching of GPU event IDs into queryable entities and cross-slice edges; risk is unbounded per-`event_id` vectors/maps because no cleanup is visible, plus late/out-of-order arrivals can create many flows. Study note: event IDs are the join key, and correlation is intentionally symmetric for “seen before” and “seen later” cases.
