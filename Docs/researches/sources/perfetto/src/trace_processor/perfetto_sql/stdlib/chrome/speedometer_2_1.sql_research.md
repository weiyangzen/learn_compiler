# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_2_1.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_2_1.sql`
Purpose: reconstructs Speedometer 2.1 benchmark measures, iterations, aggregate score, and renderer main thread from user timing slices.

Important symbols/configuration: `_chrome_speedometer_2_1_mark_name` enumerates expected suite/test/mark combinations; `chrome_speedometer_2_1_measure` ranks marks per name into iterations, uses `lag` to align `start/sync-end/async-end`, filters to `mark_count = 3`, then emits `sync` and `async` measures; `chrome_speedometer_2_1_iteration` computes per-suite totals and iteration geomean/score using `exp(avg(ln(...)))`; score formula is `1000 / geomean * 60 / 3`.

Dependencies: `slice`, `thread_track`, window functions, `blink.user_timing` category.

Integration role: converts raw timing marks into benchmark-friendly intervals and summary stats, then feeds the umbrella `speedometer.sql`.

Risks/study notes: relies on exact mark names and complete triplets, so truncated traces silently drop tests; `chrome_speedometer_2_1_renderer_main_utid()` selects all matching tracks and returns `utid` without limiting, so multi-thread ambiguity depends on caller expectations.
