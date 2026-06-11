# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_slices.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/relevant_slices.sql`
Discovers the app and SurfaceFlinger slices/fences relevant to CUJ frame analysis, including `doFrame`, `DrawFrame`, HWC release, GPU completion, SF `commit`/`composite`/`onMessageInvalidate`, and `REThreaded::drawLayers`. Important helpers are `vsync_from_name`, `gpu_completion_fence_id_from_name`, `find_android_jank_cuj_sf_main_thread_slice`, and tables such as `android_jank_cuj_do_frame_slice`, `android_jank_cuj_draw_frame_slice`, `android_jank_cuj_gpu_completion_slice`, `android_jank_cuj_sf_root_slice`, and `android_jank_cuj_sf_draw_layers_slice`. Risks/study notes: almost all matching is based on exact slice-name formats and embedded IDs, malformed/nested `doFrame` slices are explicitly filtered, and several dependencies (`_android_jank_cuj_do_frames`, `_android_jank_cuj_app_sf_frame_timeline_match`) are expected from prior modules.
