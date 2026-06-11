# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer.sql`
Purpose: version-agnostic wrapper over Speedometer 2.1 and 3 modules.

Important symbols/configuration: includes `chrome.speedometer_2_1` and `chrome.speedometer_3`; `_chrome_speedometer_version()` picks the version with the larger measure count; `chrome_speedometer_measure` and `chrome_speedometer_iteration` union both versions then filter to the chosen one; `chrome_speedometer_score()` and `chrome_speedometer_renderer_main_utid()` dispatch with `iif`.

Dependencies: hard dependency on both versioned modules and their exported tables/functions.

Integration role: provides a single API surface for queries that do not want version branching.

Risks/study notes: version selection is heuristic by row count, not explicit metadata; traces containing partial data from both versions could pick the wrong branch.
