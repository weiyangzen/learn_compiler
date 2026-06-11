# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_surfaceflinger.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_surfaceflinger.sql`
Builds SurfaceFlinger metrics by composing three `frame_missed.sql` runs, discovering SurfaceFlinger thread tracks, pairing GPU-fence start/end slices, and emitting overall/per-display missed-frame statistics. Core objects are `surfaceflinger_track`, `gpu_waiting_start`, `gpu_waiting_end`, `gpu_waiting_span`, `display_ids`, `metrics_per_display`, and final `android_surfaceflinger_output`; dependencies are `process`, `thread`, `thread_track`, `slices`, and `AndroidSurfaceflingerMetric_*` protos. Risks/study notes: GPU-wait pairing assumes fence IDs and event ordering line up cleanly, only specific slice-name formats are recognized, and the missed-frame helper metrics assume one matching counter track per configured track name.
