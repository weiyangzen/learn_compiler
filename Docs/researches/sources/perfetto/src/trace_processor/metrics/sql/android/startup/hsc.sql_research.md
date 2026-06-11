# Research: sources/perfetto/src/trace_processor/metrics/sql/android/startup/hsc.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/startup/hsc.sql`
- Purpose: computes heuristic startup completion (`hsc_based_startup_times`) from frame timing and app-specific markers.
- Important symbols: `functions`, `animators`, `android_frame_times`, `android_render_frame_times`; many `UNION ALL` branches encode per-app completion rules via frame ordinal, animator completion, or marker slices.
- Dependencies/integration: imports `android.startup.startups`; joins `slices`, `thread_track`, `process_track`, `thread`, `process`, and `android_startups`; acts as a legacy heuristic timing model.
- Risks/study notes: highly brittle by design: package-name globs, hard-coded frame numbers, and global marker subqueries can drift as apps change instrumentation or rendering behavior.
