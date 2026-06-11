# Research: sources/perfetto/protos/perfetto/trace/gpu/gpu_track_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/gpu_track_event.proto`
TrackEvent extension schema for GPU correlation. It defines `GpuApi`, `GpuCorrelation`, and extends `TrackEvent` with `gpu_correlation` and `gpu_api` at fields `3000-3001`. Integration depends on public import of `track_event.proto`; study note is that enum values intentionally match `InternedGraphicsContext.Api`, reducing translation glue.
