# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/surfaceflinger.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/surfaceflinger.sql`
Purpose: adds SurfaceFlinger-specific helpers for thread lookup, app-to-SF frame matching, CUJ frame-boundary extraction, and workload summary decoding. Key symbols: `_android_sf_process`, `_android_sf_main_thread`, `_android_sf_thread`, `android_app_to_sf_frame_timeline_match`, `_find_android_jank_cuj_sf_main_thread_slice`, `_android_jank_cuj_sf_main_thread_frame_boundary`, `android_surfaceflinger_workloads`; dependency is `android.cujs.base`. Integration role: bridges app frame timelines to SurfaceFlinger execution and reads the structured `WorkloadSummary` rendering slice. Risks/study: many joins assume one SF process named `/system/bin/surfaceflinger` and exact slice-name conventions like `commit *`, `composite *`, or `onMessageInvalidate *`.
