# Research: sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.cc`
- Purpose: Pixel display-specific tracker for DPU timeout/missing/vblank IRQ tracepoints, mapping them to slices with structured args.
- Important symbols: each `ParseDpuDisp*` method builds or reuses a `SliceBlueprint` keyed by panel/display id and creates zero-duration scoped slices for anomalies, while `ParseDpuDispVblankIrqEnable` opens/closes a duration slice based on `enable()`.
- Dependencies/integration: uses pbzero `dpu` events, `TrackTracker`, `SliceTracker`, and `Variadic` args. Cached string ids define slice names and arg keys.
- Risks/study notes: visible code mixes `display_id`, `id`, and `output_id` concepts; vblank blueprint dimension name says `display_id` but track is interned with `output_id()`. Timeout/missing events are instantaneous and preserve raw payload only as args.
