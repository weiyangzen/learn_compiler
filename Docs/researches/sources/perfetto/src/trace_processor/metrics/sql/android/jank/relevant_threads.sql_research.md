# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_threads.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_threads.sql`
Resolves per-CUJ app threads (main/UI, GPU completion, HWC release) and SurfaceFlinger threads/processes needed by later CUJ metrics. Core tables/functions are `android_jank_cuj_main_thread`, `android_jank_cuj_gpu_completion_thread`, `android_jank_cuj_hwc_release_thread`, `android_jank_cuj_sf_process`, `android_jank_cuj_sf_main_thread`, `android_jank_cuj_sf_thread`, `android_jank_cuj_sf_gpu_completion_thread`, and `android_jank_cuj_sf_render_engine_thread`. Integration role is thread discovery; study note: thread selection is partly structural (`is_main_thread`) and partly name/module driven.
