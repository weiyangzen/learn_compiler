# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/sysui_cujs.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/sysui_cujs.sql`
Purpose: defines SysUI-specific jank and latency CUJ tables, then unifies them. Important symbols: `android_sysui_jank_cujs`, `_latency_cuj_tracks`, `_latency_cuj_markers`, `android_sysui_latency_cujs`, `android_jank_latency_cujs`. Deps: `android.frames.timeline`, `android.cujs.base`. Integration role: higher-level CUJ product surface for System UI analyses. Risks/study notes: latency CUJ UI thread is set to `upid` in the unioned table comment/code mismatch territory, jank boundary logic differs slightly from base CUJ table, and state is inferred from marker presence.
