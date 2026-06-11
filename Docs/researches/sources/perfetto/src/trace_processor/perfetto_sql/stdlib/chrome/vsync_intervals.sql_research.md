# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/vsync_intervals.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/vsync_intervals.sql`
Purpose: exposes VSync-to-VSync timing and an average VSync interval helper.

Important symbols/configuration: `chrome_vsync_intervals` uses `lead(ts)` partitioned by `track_id`; `chrome_calculate_avg_vsync_interval(begin_ts, end_ts)` averages `time_to_next_vsync` within a window and falls back to `1e+9 / 60`.

Dependencies: `slice` table; assumes `name = "VSync"` events exist.

Integration role: utility for frame/gesture metrics that need refresh-rate estimates.

Risks/study notes: fallback assumes 60Hz; multi-track VSync sources are averaged together only if caller queries the table directly; boundary condition uses strict `>` and `<`, excluding endpoints.
