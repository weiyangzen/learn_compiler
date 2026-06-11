# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/threads.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/threads.sql`
Purpose: projects per-CUJ thread/track IDs for app threads, with a concrete RenderThread table. Important symbols: function `android_jank_cuj_app_thread`, table `android_jank_cuj_render_thread`. Deps: `android.cujs.base`, `thread`, `thread_track`. Integration role: small join helper for CUJ-centric thread analysis. Risks/study notes: exact-name matching on `thread.name` is strict and may miss OEM-renamed threads.
