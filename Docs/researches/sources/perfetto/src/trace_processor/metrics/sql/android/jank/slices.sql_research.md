# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/slices.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/slices.sql`
Materializes broad CUJ-bounded slice tables for app threads, app main/render threads, SurfaceFlinger threads, SurfaceFlinger main thread, and SurfaceFlinger RenderEngine. Key outputs are `android_jank_cuj_slice`, `android_jank_cuj_main_thread_slice`, `android_jank_cuj_render_thread_slice`, `android_jank_cuj_sf_slice`, `android_jank_cuj_sf_main_thread_slice`, and `android_jank_cuj_sf_render_engine_slice`; dependencies are previously computed CUJ boundaries plus `thread`, `thread_track`, and `slice`. Integration role is providing reusable slice domains for later queries; study note: the joins intentionally keep slices that started before a boundary but overlap it, to analyze frame-start delays.
