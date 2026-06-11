# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/frames.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/frames.sql`
Builds frame-level app and SurfaceFlinger CUJ tables by joining CUJ vsync boundaries, actual/expected frame timelines, callback-miss info, and previously extracted frame/slice metadata. Core outputs are `android_jank_cuj_frame_timeline`, `android_jank_cuj_layer_name`, `android_jank_cuj_frame`, and `android_jank_cuj_sf_frame`; dependencies include `android.frames.jank_type`, `android.frames.timeline`, and prior CUJ-boundary tables. Integration role is the canonical per-frame jank dataset; risks/study notes: layer filtering depends on `layer_id` and `layer_name` formatting, expected duration falls back to a hard-coded ~60 Hz budget, and “missed” booleans are aggregated across layers.
