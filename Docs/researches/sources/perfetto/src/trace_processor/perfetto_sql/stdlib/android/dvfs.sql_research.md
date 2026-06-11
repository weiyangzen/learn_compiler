# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/dvfs.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/dvfs.sql`
Purpose: exposes selected DVFS counters as intervals and summary statistics/residency. Important symbols: view `android_dvfs_counters`, table `android_dvfs_counter_stats`, view `android_dvfs_counter_residency`. Deps: `counter`, `counter_track`, window functions; integration role: curated frequency-domain analysis for known counter names. Risks/study notes: supported counters are a hard-coded allowlist, so device variation can lead to empty/partial outputs.
